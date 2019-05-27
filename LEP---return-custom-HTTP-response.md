# LEP - return custom HTTP response

```groovy
import org.springframework.http.ResponseEntity

...

// return HTTP response with status code 201, additional header and new body
return ResponseEntity.status(201)
    .header("X-B3-TraceId", java.util.UUID.randomUUID().toString())
    .body(request)
```

[ResponseEntity](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) represents the whole HTTP response: status code, headers, and body. Because of it, we can use it to fully configure the HTTP response.

