**==> writing still in progress [[issue](https://github.com/Numichi/reactive-logger/issues/2)] <==**

## Documentation

### MDC & MDCContext

**This MDC does not match the MDC of slf4j!** It is a standard Map interface implementation plus it contains a special key for context
search. If you want to use a context for logging, such as the MDC of slf4j, then this new MDC will help you. A fundamental problem is that
slf4j stores data on the LocalThread, while in a reactive environment, the data are given according to context. So it is necessary to create
a map that we store on a special ID. This ID is mdcContextId. If would you like to store multiple contexts in parallel? Yes, you can. Them
separated by context key.

On Java, **MDCContext** is a handler. It can store and retrieve MDC from the reactive context. The right tools are also available for
Kotlin. See table.

#### Usage Java

| Method                                                | Return     | Behavior                                                                                                 | Available |
|-------------------------------------------------------|------------|----------------------------------------------------------------------------------------------------------|-----------|
| MDCContext.read()                                     | Mono\<MDC> | Search the default ID and returns your MDC. If you can't find it will throw InvalidContextDataException. | v1.0.0    |
| MDCContext.read(String)                               | Mono\<MDC> | Same, just you can enter the ID what looking for                                                         | v1.0.0    |
| MDCContext.read(ContextView)                          | Mono\<MDC> | Based on the default key and from the specified source context.                                          | v1.0.0    |
| MDCContext.read(ContextView, String)                  | Mono\<MDC> | In essence, we look for the given ID in the given context.                                               | v1.0.0    |
| MDCContext.put(Context, Map\<String, String>)         | Context    | Store data with default context ID                                                                       | v1.0.0    |
| MDCContext.put(Context, String, Map\<String, String>) | Context    | Store data with specified context ID                                                                     | v1.0.0    |
| MDCContext.put(Context, MDC)                          | Context    | Store data by MDC                                                                                        | v1.0.0    |
| MDCContext.put(Context, MDC...)                       | Context    | Store data by more MDC (different contextID)                                                             | v1.1.0    |

#### Usage Kotlin

| Method                                                        | Return  | Behavior                                                    | Available |
|---------------------------------------------------------------|---------|-------------------------------------------------------------|-----------|
| suspend fun readMDC()                                         | MDC     | like: MDCContext.read()                                     | v1.0.0    |
| suspend fun readMDC(String)                                   | MDC     | like: MDCContext.read(String)                               | v1.0.0    |
| fun readMDC(ContextView?)                                     | MDC     | like: MDCContext.read(ContextView)                          | v1.0.0    |
| fun readMDC(contextView: ContextView?, mdcContextKey: String) | MDC     | like: MDCContext.read(ContextView, String)                  | v1.0.0    |
| fun putMdc(Context, Map\<String, String>)                     | Context | like: MDCContext.put(Context, Map\<String, String>)         | v1.1.0    |
| fun putMdc(Context, String, Map\<String, String>)             | Context | like: MDCContext.put(Context, String, Map\<String, String>) | v1.1.0    |
| fun putMdc(Context, MDC)                                      | Context | like: MDCContext.put(Context, MDC)                          | v1.1.0    |
| fun putMdc(Context, vararg MDC)                               | Context | like: MDCContext.put(Context, MDC...)                       | v1.0.0    |

Of course, putMdc is interchangeable with MDCContext in a Kotlin environment.

```java
// Java
public class Example {
    /**
     * Context: {"DEFAULT_REACTOR_CONTEXT_MDC_KEY": {"mdcKey": "mdcValue"}}
     * MDC: {"mdcKey": "mdcValue"}
     */
    public Mono<Context> example() {
        return logger.info("message")
            .flatMap(ctx -> Mono.just(1));
    }
    
    public Mono<Integer> defineMdc() {
        return MDCContext.read()
            .onErrorResume(throwable -> Mono.just(new MDC())) // if not exist ContextID, will throw exception
            .doOnNext(mdc -> mdc.put("mdcKey", "mdcValue"))
            .flatMap(mdc -> example().contextWrite(context -> MDCContext.put(context, mdc)));
    }
}
```

### ReactiveLogger

You will find two types of `ReactiveLogger` classes in `io.github.numichi.reactive.logger.kotlin`
and `io.github.numichi.reactive.logger.java` packages. The function of the two classes is the same, but typically the kotlin class is a
proxy for the java class. So we have a choice them by language.

In spite of all these, there is a difference between Java and Kotlin return values.

- **Java**: All logger method will return `Mono<Context>` what you have to be able to subscription it.
- **Kotlin**: In contrast, the methods provided by the Kotlin class return with a `Unit` because no subscription is required in the
  Coroutine environment. Also, the methods are `suspend` methods.

```java
// JAVA

import io.github.numichi.reactive.logger.java.ReactiveLogger;
import reactor.core.publisher.Mono;
import reactor.util.context.Context;

public class Example {
    private static ReactiveLogger logger = ReactiveLogger.builder().build();
    
    public Mono<Context> example() {
        return logger.info("message");
    }
}

```

```kotlin
// KOTLIN
import io.github.numichi.reactive.logger.kotlin.ReactiveLogger

class Example2 {
    private val logger: ReactiveLogger = ReactiveLogger.builder().build()

    suspend fun example(): Unit {
        logger.info("message")
    }
}
```

#### ReactiveLogger Building