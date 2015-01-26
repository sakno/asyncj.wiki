Since JAX-RS version 2.0 asynchronous REST operations are supported via [AsyncResponse](http://docs.oracle.com/javaee/7/api/javax/ws/rs/container/AsyncResponse.html) interface. AsyncJ Framework provides a bridge between this interface and AsyncJ asynchronous results. This bridge enables you to write JAX-RS services in the asynchronous manner without big efforts.

For more information, see [AsyncResponseUtils](../blob/master/jaxrs/src/main/java/asyncj/extensions/jaxrs/AsyncResponseUtils.java) class.

```java
import asyncj.ActiveObject;
import asyncj.AsyncUtils;

import javax.inject.Singleton;
import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;
import javax.ws.rs.QueryParam;
import javax.ws.rs.container.AsyncResponse;
import javax.ws.rs.container.Suspended;
import javax.ws.rs.core.MediaType;

import static asyncj.extensions.jaxrs.AsyncResponseUtils.*;

@Path("/")
@Singleton
public final class SimpleServiceImpl extends ActiveObject {

    public SimpleServiceImpl() {
        super(AsyncUtils.getGlobalScheduler());
    }

    @GET
    @Path("/simpleGet")
    @Produces(MediaType.TEXT_PLAIN)
    public void simpleGet(@Suspended final AsyncResponse response) {
        successful("Hello, ")
                .then((String value) -> value + "world!")
                .then(responseTask(response));
    }

    @GET
    @Path("/array")
    @Produces(MediaType.TEXT_PLAIN)
    public void emulateWork(@Suspended final AsyncResponse response,
                            @QueryParam("length") final int length) {
        reduceUntil(cond -> cond == 0 ? null : cond - 1,
                (accumulator, cond) -> cond + accumulator,
                length,
                "")
                .onCompleted(responseCallback(response));
    }
}
```

Alternatives:
* [Vert.x](http://vertx.io/) - [Netty](http://netty.io/)-based framework for the JVM that's designed for modern mobile, web, and enterprise applications.