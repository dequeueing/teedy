Change note

- docs-web/pom.xml: changed Jetty dev profile `webApp.contextPath` from `/docs-web` to `/`.
- docs-web/src/dev/resources/hibernate.properties: changed `hibernate.connection.url` from `jdbc:h2:mem:docs` to `jdbc:h2:file:${docs.home}/db/docs;CACHE_SIZE=65536;LOCK_TIMEOUT=10000`.
- Why: in dev mode, `hibernate.properties` is loaded first by `com.sismics.util.jpa.EMF`, so the old `jdbc:h2:mem:docs` setting forced an in-memory database and lost state on restart.
- Effect: Teedy is served at `http://localhost:8080/`, and dev data persists on disk under `../data/docs/db/` via the existing `docs.home=../data/docs` system property.
- Validation: ran `mvn -pl docs-web -DskipTests package`; build succeeded.
- Remaining action: restart the running Jetty process to load the new config.
- Launch location: run Teedy from `docs-web/` because the root `pom.xml` is only an aggregator project with `packaging` = `pom`, while `docs-web/pom.xml` is the runnable web module with `packaging` = `war` and contains the Jetty configuration.
- Equivalent root command: `mvn -pl docs-web jetty:run` from the repository root still targets the `docs-web` module, not the parent project itself.




# How to launch Teedyx  
### Launch the build

From the root directory:

```console
mvn clean -DskipTests install
```

### Run a stand-alone version

From the `docs-web` directory:

```console
mvn jetty:run
```

