# Spring Boot REST Client Error Handling Tutorial

In this tutorial you will build a Spring Boot application that calls an external HTTP API and learn how to handle 
errors the right way. We will start with a bare-bones request using `RestClient`, then progressively layer on best 
practices until we have a production-ready setup.

**httpbin.org** is our stand-in for any third-party API. It echoes back request data and, crucially, lets us request 
any HTTP status code on demand (`/status/{code}`), which makes it perfect for testing error-handling paths.

## Prerequisites

- Java 25
- Spring Boot 4.0.4
- Maven

---

## 1. Project Setup

Generate a new project at [start.spring.io](https://start.spring.io) with the following dependencies:

- **Spring Web** (`spring-boot-starter-webmvc`)
- **RestClient** (`spring-boot-starter-restclient`)

Add the base URL for httpbin to `application.yml`:

```yaml
spring:
  application:
    name: rcerrors

httpbin.base-url: https://httpbin.org
```

---

## 2. Your First REST Client Request

The quickest way to get started is to inject `RestClient.Builder` directly into your controller, build a client, and fire off a request:

```java
@RestController
public class HttpBinController {

    private final RestClient client;

    public HttpBinController(RestClient.Builder builder) {
        this.client = builder
                .baseUrl("https://httpbin.org")
                .build();
    }

    @GetMapping("/get")
    public String get() {
        return client.get()
                .uri("/get")
                .retrieve()
                .body(String.class);
    }

    @GetMapping("/get/status/{code}")
    public ResponseEntity<String> getStatusCode(@PathVariable Integer code) {
        ResponseEntity<Void> response = client.get()
                .uri("/status/{code}", code)
                .retrieve()
                .toBodilessEntity();

        return ResponseEntity.ok("Success: " + response.getStatusCode().value());
    }
}
```

Run the app and hit `http://localhost:8080/get`. You should see the JSON response from httpbin echoed back. Now try `http://localhost:8080/get/status/200` — you will see `Success: 200`.

But what happens when you hit `http://localhost:8080/get/status/404`?

---

## 3. The Default Error Behavior (The Problem)

When `RestClient` receives a 4xx or 5xx response it throws an `HttpClientErrorException` or `HttpServerErrorException` by default. 
That exception bubbles up through your controller and Spring turns it into a generic **500 Internal Server Error** with a stack trace.

Your caller sees something like:

```json
{
  "status": 500,
  "error": "Internal Server Error"
}
```

This is bad for two reasons:

1. **It leaks implementation details.** The consumer of your API shouldn't know you're calling httpbin under the hood.
2. **The response body is unstructured.** There is no consistent format for the error, making it hard for clients to handle programmatically.

We need to take control of what happens when the downstream API returns an error.

---

## 4. Per-Request Error Handling with `.onStatus()`

One approach is to use `.onStatus()` on individual requests to suppress the default exception and inspect the status yourself:

```java
@GetMapping("/get/status/{code}")
public ResponseEntity<String> getStatusCode(@PathVariable Integer code) {
    ResponseEntity<Void> response = client.get()
            .uri("/status/{code}", code)
            .retrieve()
            .onStatus(HttpStatusCode::isError, (req, res) -> {}) // suppress default exception
            .toBodilessEntity();

    if (response.getStatusCode() == HttpStatus.NOT_FOUND) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body("Resource not found");
    }

    if (response.getStatusCode() == HttpStatus.INTERNAL_SERVER_ERROR) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("Internal server error");
    }

    if (response.getStatusCode() == HttpStatus.UNAUTHORIZED) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body("Not authorized");
    }

    if (response.getStatusCode().is5xxServerError()) {
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).body("Downstream error");
    }

    if (response.getStatusCode().is2xxSuccessful()) {
        return ResponseEntity.ok("Success: " + response.getStatusCode().value());
    }

    return ResponseEntity.status(response.getStatusCode()).body("Unexpected status");
}
```

This works, but look at how much code it takes for a single endpoint. Now imagine writing this in every controller method that calls the same client. The duplication becomes painful fast.

Instead of handling errors at each call site, we can move the logic up to the builder itself.

---

## 5. Centralized Error Handling with `defaultStatusHandler`

The `RestClient.Builder` supports a `.defaultStatusHandler()` that fires automatically for every request made through that client. Add it right in the constructor where we build the client:

```java
public HttpBinController(RestClient.Builder builder) {
    this.client = builder
            .baseUrl("https://httpbin.org")
            .defaultStatusHandler(HttpStatusCode::isError, (request, response) -> {
                if (response.getStatusCode().is4xxClientError()) {
                    throw new HttpClientErrorException(response.getStatusCode(),
                            "Client error calling " + request.getURI());
                }
                throw new HttpServerErrorException(response.getStatusCode(),
                        "Server error calling " + request.getURI());
            })
            .build();
}
```

Now every request through this client gets the same error handling — no more per-request boilerplate. The controller methods go back to just the happy path.

But there's a problem: the `defaultStatusHandler` throws `HttpClientErrorException` and `HttpServerErrorException`, and without anything to catch them, Spring still converts them into a generic error response. We need a global exception handler.

---

## 6. Global Exception Handler

Create a `@RestControllerAdvice` class that catches `HttpStatusCodeException` (the parent of both `HttpClientErrorException` and `HttpServerErrorException`) and returns a structured [RFC 7807 Problem Detail](https://www.rfc-editor.org/rfc/rfc7807) response:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(HttpStatusCodeException.class)
    public ProblemDetail handle(HttpStatusCodeException ex) {
        return ProblemDetail.forStatusAndDetail(ex.getStatusCode(), ex.getMessage());
    }
}
```

Now hit `http://localhost:8080/get/status/404` and instead of a generic 500 you get:

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "404 Client error calling https://httpbin.org/status/404"
}
```

The status code is correct and the response body is structured. This is already a huge improvement. But look at how much configuration is piling up in the controller constructor — the base URL, the status handler, and soon timeouts and more. This doesn't belong in a controller. Let's extract it.

---

## 7. Extract the RestClient into Configuration

Create a `@Configuration` class that exposes the `RestClient` as a bean. This gives us a dedicated place for all client setup — base URL, error handling, timeouts — and makes the client reusable across multiple controllers or services.

```java
@Configuration
public class RestClientConfig {

    @Value("${httpbin.base-url}")
    private String baseUrl;

    @Bean
    public RestClient httpBinClient(RestClient.Builder builder) {
        return builder
                .baseUrl(baseUrl)
                .defaultStatusHandler(HttpStatusCode::isError, (request, response) -> {
                    if (response.getStatusCode().is4xxClientError()) {
                        throw new HttpClientErrorException(response.getStatusCode(),
                                "Client error calling " + request.getURI());
                    }
                    throw new HttpServerErrorException(response.getStatusCode(),
                            "Server error calling " + request.getURI());
                })
                .build();
    }
}
```

Now the controller simply injects the pre-configured `RestClient`:

```java
@RestController
public class HttpBinController {

    private final RestClient client;

    public HttpBinController(RestClient client) {
        this.client = client;
    }

    @GetMapping("/get")
    public String get() {
        return client.get()
                .uri("/get")
                .retrieve()
                .body(String.class);
    }

    @GetMapping("/get/status/{code}")
    public ResponseEntity<String> getStatusCode(@PathVariable Integer code) {
        ResponseEntity<Void> response = client.get()
                .uri("/status/{code}", code)
                .retrieve()
                .toBodilessEntity();

        return ResponseEntity.ok("Success: " + response.getStatusCode().value());
    }
}
```

The controller is clean, the error handling is centralized, and the base URL comes from configuration instead of a hard-coded string. Now let's improve the exceptions we throw.

---

## 8. Custom Exception Hierarchy

Define domain-specific exceptions so your global handler can treat different error scenarios differently.

```java
public class ApiException extends RuntimeException {
    private final HttpStatusCode statusCode;

    public ApiException(String message, HttpStatusCode statusCode) {
        super(message);
        this.statusCode = statusCode;
    }
}
```

```java
public class NotFoundException extends ApiException {
    public NotFoundException(String message) {
        super(message, HttpStatus.NOT_FOUND);
    }
}
```

Now refine the `defaultStatusHandler` to throw these:

```java
@Bean
public RestClient httpBinClient(RestClient.Builder builder) {
    return builder
            .baseUrl(baseUrl)
            .defaultStatusHandler(HttpStatusCode::isError, (request, response) -> {
                if (response.getStatusCode() == HttpStatus.NOT_FOUND) {
                    throw new NotFoundException("Resource not found");
                }
                throw new ApiException("Unexpected error", response.getStatusCode());
            })
            .build();
}
```

A 404 from httpbin now becomes a `NotFoundException`. Everything else becomes a generic `ApiException`. The controller stays clean — it only deals with the happy path.

---

## 9. Expand the Global Exception Handler

Now that we have custom exceptions, expand the `GlobalExceptionHandler` we created in step 6 to handle them. Add dedicated `@ExceptionHandler` methods for `NotFoundException` and `ApiException`:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(HttpStatusCodeException.class)
    public ProblemDetail handle(HttpStatusCodeException ex) {
        return ProblemDetail.forStatusAndDetail(ex.getStatusCode(), ex.getMessage());
    }

    @ExceptionHandler(NotFoundException.class)
    public ProblemDetail handleNotFound(NotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(ApiException.class)
    public ProblemDetail handleApiError(ApiException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_GATEWAY, ex.getMessage());
    }
}
```

Now hit `http://localhost:8080/get/status/404` and you get:

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "Resource not found"
}
```

Hit `http://localhost:8080/get/status/500` and you get:

```json
{
  "type": "about:blank",
  "title": "Bad Gateway",
  "status": 502,
  "detail": "Unexpected error"
}
```

Clean, consistent, and your callers never see a stack trace or learn that httpbin is behind the curtain.

---

## 10. Add Timeouts

Right now a slow or unresponsive `httpbin.org` will hang your thread indefinitely. Add connect and read timeouts through a `SimpleClientHttpRequestFactory`:

```java
@Bean
public RestClient httpBinClient(RestClient.Builder builder) {
    SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
    factory.setConnectTimeout(Duration.ofSeconds(3));
    factory.setReadTimeout(Duration.ofSeconds(5));

    return builder
            .baseUrl(baseUrl)
            .requestFactory(factory)
            .defaultStatusHandler(HttpStatusCode::isError, (request, response) -> {
                if (response.getStatusCode() == HttpStatus.NOT_FOUND) {
                    throw new NotFoundException("Resource not found");
                }
                throw new ApiException("Unexpected error", response.getStatusCode());
            })
            .build();
}
```

If httpbin doesn't respond within 3 seconds on connect or 5 seconds on read, the request fails fast instead of blocking forever.

---

## 11. Retry with `@Retryable`

Spring Framework 7 (and Spring Boot 4) ship with built-in retry support. httpbin's `/unstable` endpoint randomly returns 200 or 500, making it a perfect candidate.

Add `spring-boot-starter-aop` to your dependencies — the retry annotations need it for proxying:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

Enable retry on your application class:

```java
@SpringBootApplication
@EnableRetry
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

Then add a new endpoint to the controller. The `@Retryable` annotation will automatically retry when an `ApiException` is thrown — up to 3 times, with an exponential backoff starting at 1 second:

```java
private static final Logger log = LoggerFactory.getLogger(HttpBinController.class);

@Retryable(includes = ApiException.class, maxRetries = 3, delay = 1000L, multiplier = 2)
@GetMapping("/unstable")
public String getUnstable() {
    log.info("Attempting to call /unstable...");
    return client.get()
            .uri("/unstable")
            .retrieve()
            .body(String.class);
}
```

Hit `http://localhost:8080/unstable` and watch the logs. If httpbin returns a 500, the `defaultStatusHandler` throws an `ApiException`, and `@Retryable` catches it and tries again. You will see multiple "Attempting to call /unstable..." log lines before it either succeeds or exhausts all retries.

---

## Recap

| Step | What You Added |
|------|---------------|
| 1 | Project with RestClient dependency |
| 2 | Inline `RestClient` in the controller — make a request |
| 3 | Saw the default 500 blow-up on error status codes |
| 4 | Per-request `.onStatus()` — works but doesn't scale |
| 5 | Centralized `defaultStatusHandler` on the builder |
| 6 | Global `@RestControllerAdvice` to catch exceptions with `ProblemDetail` |
| 7 | Extracted `RestClient` bean into `@Configuration` |
| 8 | Custom exception hierarchy (`ApiException`, `NotFoundException`) |
| 9 | Expanded global handler for custom exceptions |
| 10 | Connect and read timeouts |
| 11 | `@Retryable` for automatic retry with exponential backoff |
