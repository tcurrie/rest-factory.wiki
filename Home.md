# rest-factory

**Simple rest client-server factory, you give it a url, it does the rest!**

On the service side:

1. Add the servlet:


    <!-- Generated Rest servlet -->
    <servlet>
        <servlet-name>generated-rest</servlet-name>
        <servlet-class>simple.rest.factory.service.GeneratedRestService</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>generated-rest</servlet-name>
        <url-pattern>/generated-rest/*</url-pattern>
    </servlet-mapping>

2. Annotate any classes you want to expose:

        @RestService
        public class TestService implements TestApi {

On the client side:

1. Create a client instance:

        final TestApi client = simple.rest.factory.client.RestClientFactory.create(TestApi.class, ()->url);
