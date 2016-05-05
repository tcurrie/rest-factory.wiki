# rest-factory

**Simple rest client-server factory, you give it a url, it does the rest!**


        final TestApi client = RestClientFactory.create(TestApi.class, ()->url);
