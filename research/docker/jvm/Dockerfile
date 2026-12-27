# The JVM adapter's image: the pinned official Gradle image (Eclipse Temurin
# JDK 25) with the adapter compiled in, so a run needs no network.
#
# - One stage, not a build stage plus a JRE: the runner reports this `FROM` as
#   the image a column ran on, so it must be the one that runs.
FROM gradle:9.9.3-jdk25-noble@sha256:4de4eebdeeaa58e2205e7705caa5260132b246b08ec70f3b154040e0c9a5a59e

WORKDIR /opt/jvm-adapter

# The build files alone first, so resolving the libraries and the Kotlin
# compiler is cached until a version changes, not on every adapter edit.
COPY build.gradle.kts settings.gradle.kts ./
RUN gradle --no-daemon --quiet resolveDependencies

# Then the sources, compiled offline against the jars cached above, so an edit
# rebuilds only from here; `installDist` lays the classes and every jar out
# under `build/install`, the classpath the entrypoint runs. The XML Schema
# column's schema is shared with the `xml-schema` service, so it comes from
# the `adapters` build context, into the resources the jar bundles.
COPY src ./src
COPY --from=adapters xml-schema.xsd ./src/main/resources/
RUN gradle --no-daemon --offline --quiet installDist

# `java` expands the classpath wildcard itself, so no shell or start script
# stands between the runner and the JVM.
ENTRYPOINT ["java", "-cp", "/opt/jvm-adapter/build/install/jvm-adapter/lib/*", "com.safefns.research.Main"]
