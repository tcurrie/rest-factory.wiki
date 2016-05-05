The motivation of this library is to reduce the amount of boilerplate code needed to create a rest service and matching client without resorting to a code generator.  Ideally you would publish an api composed of interfaces and the supporting model objects.  On the service side you would provide an implementation of the interface and annotate it as a RestService.  On the client side you would import the interface that you need and create a client instance using a static factory method, providing it a base url supplier.
   
On the service side:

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

        @RestService
        public class TestService implements TestApi {

On the client side:

1. Create a client instance:

        final TestApi client = simple.rest.factory.client.RestClientFactory.create(TestApi.class, ()->url);
