This document is a means to guide you with the migration from Spring Cloud Data Flow v1.x to the v2.0 release. 

# General

The primary motivation for the v2.0 is to bring the Spring Cloud Data Flow foundation up-to-date with Spring Boot and Spring Cloud's latest stack (v2.1, as of Jan 2019), and likewise to also bring JDK 9, JDK 10, and JDK 11 compatibility.

**Spring Cloud Data Flow v2.0 _requires_ Java 8 or later**. Java 6 and Java 7 are no longer supported.

# Highlights

Following are the important themes to pay attention to when switching over from v1.x to v2.0.

- [Single-server for all the supported platforms](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#single-server-for-all-the-supported-platforms)
- [Classic mode is deprecated](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#classic-mode-is-deprecated)
- [Configuration format changes](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#configuration-format-changes)
- [Configuration changes for Kubernetes](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#configuration-property-formatting-changes)
- [Deprecating Metrics Collector in favor of Micrometer](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#metrics-collector-is-deprecated-in-favor-of-micrometer)
- [Analytics component moved to a standalone application](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#analytics-component-moved-to-a-standalone-application)
- [Security changes](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#security-changes)
- [Changes to whitelist-properties](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#changes-to-whitelist-properties)
- [Redesigned cloud-connectors for PCF](https://github.com/spring-cloud/spring-cloud-dataflow/wiki/Behavior-Changes-from-SCDF-1.x-to-2.0#redesigned-connectors-for-pcf)

## Single-server for all the supported platforms
Beginning with Spring Cloud Data Flow v2.0, we have consolidated the Local, Cloud Foundry, and Kubernetes servers into a single server. Instead of building, maintaining, and shipping individual server-implementations, we have consolidated them into a single server, and all the [supported platform-specific](https://github.com/spring-cloud/spring-cloud-dataflow#components) deployer implementation libraries are bundled in it.

That would mean, as a user, you don’t need to pick different JARs or Docker-images depending on what platform you want to run.

The other notable benefit to this approach is the ability to configure the single-server with multiple platform backends. The same server can be configured against Local, "n" number of Cloud Foundry org/space combinations, and as well against "n" number of Kubernetes clusters and the associated namespace. At the time of stream-deployment or task-launches, you would be able to pick-and-choose the platform where you want to orchestrate the deployment. It would further simplify and promote CI/CD practices for data pipelines.

The [getting-started](http://docs.spring.io/spring-cloud-dataflow/docs/2.0.0.BUILD-SNAPSHOT/reference/htmlsingle/#getting-started) steps for each platform remains mostly the same. One significant change is how Tasks are configured, as we are opening up the capability for Tasks to be launched across different platforms as well.

Lastly, we intend to continue to support the Spring Cloud Data Flow's v1.x branch of CloudFoundry-server, Local-server, and Kubernetes-server for a period of at least a year from the general availability of v2.0 GA release.

## Classic-mode is deprecated
The 1.x series, we used to have two different modes for streams, i.e., Classic and Skipper-modes. In v2.0, there is just one mode, and it is the Skipper-mode by default to deploy streams. In this mode, it is _required_ to provision and configure Skipper as a companion service to SCDF, not only to deploy and manage event-driven streaming applications but also leverage Skipper to rolling-upgrade and rolling-downgrade them. 

The Data Flow server creates and launches tasks as before, so no change between 1.x and 2.0; however, there's additional flexibility now to pick-and-choose the platform backend to orchestrate Tasks.

## Configuration format changes
With there's only a single server (single binary), it is possible to define multiple platform backends as discussed earlier. To define multiple platform backends, please follow the conventions defined in Skipper [TODO: link or define it some more]. 

The Tasks follow a similar pattern to define the backend configurations. [TODO: add an example]

Also, with Boot 2.1.x at the foundation, we have new property "format changes" to take into account in SCDF. TODO: Define `MAVEN_REMOTEREPOSITORIES[REPO1]_URL:` and others.

## Configuration changes for Kubernetes
Any global configuration override of [KubernetesDeployerProperties](https://github.com/spring-cloud/spring-cloud-deployer-kubernetes/blob/master/src/main/java/org/springframework/cloud/deployer/spi/kubernetes/KubernetesDeployerProperties.java) such as `readinessProbeDelay`, `livenessProbePath`, or others, they should be represented in Skipper's platform-specific "account" following the conventions defined in the binder-specific configurations. 

See [`skipper-config-rabbit.yaml`](https://github.com/spring-cloud/spring-cloud-dataflow/blob/master/src/kubernetes/skipper/skipper-config-rabbit.yaml#L8-L23) and [`skipper-config-kafka.yaml`](https://github.com/spring-cloud/spring-cloud-dataflow/blob/master/src/kubernetes/skipper/skipper-config-kafka.yaml) for reference. 

Specifically, pay attention to the "accounts" hierarchy, and the relevant sub-properties chained under it - any global overrides will have to be setup at this level. 

Example:
```
data:
  application.yaml: |-
    spring:
      cloud:
        skipper:
          server:
            platform:
              kubernetes:
                accounts:
                  default:
                    livenessProbePath: /health
                    readinessProbeDelay: 120
```

## Metrics Collector is deprecated in favor of Micrometer 
Metrics and monitoring are key for streaming and batch-processing use-cases. We have had several requirements from the community and customers towards it, and to address such needs, we have created [Metrics Collector](https://github.com/spring-cloud/spring-cloud-dataflow-metrics-collector) as a means to be a companion service for SCDF, to collect, aggregate, and present streaming application message-rates via REST-API.

To support more comprehensive metrics and monitoring requirements, in v2.0, we are **deprecating Metrics Collector** in favor of Micrometer, and the desired [backend monitoring systems](https://micrometer.io/docs).

By default, we are shipping Micrometer dependency for Prometheus and InfluxDB in the [v2.1/Einstein streaming applications](https://github.com/spring-cloud-stream-app-starters/app-starters-release/releases/tag/vEinstein.M2). SCDF on the other hand, it includes the instrumentation to render the useful metrics via the sample Grafana Dashboard widgets, for both [Prometheus](https://github.com/spring-cloud/spring-cloud-dataflow/tree/master/src/grafana/prometheus/docker) and [InfluxDB](https://github.com/spring-cloud/spring-cloud-dataflow/tree/master/src/grafana/influxdb/docker).

We have also started teasing out the native integration of Grafana widgets in SCDF's dashboard. To that end, we have a simple link in stream-list page in SCDF, which can launch the Grafana dashboard with context-specific information of a stream automatically populated. 

In the future, we will explore the option to embed the widgets in SCDF's Dashboard natively.

## Analytics component moved to a standalone application
Again, in favor of what we will get out-of-the-box from Micrometer, we are deprecating Analytics support in SCDF v2.0. 

Notes:
- "Analytics" tab is removed from the Dashboard. 
- The "Analytics" code from SCDF including the UI fragments were separated into a standalone project. If someone wants to use it, they can fork the standalone project.
- Field Value Counter, Aggregate Counter, and Counter applications will be renamed to include "redis" in the name because that's the only store it supports today anyway.
- In the future, we will create Micrometer based "new apps" to replicate what the Field Value Counter, Aggregate Counter, and Counter apps have to offer today, functionality-wise.

## Security changes
TODO: Define OAuth2/OpenIDConnect architecture, benefits, and the new value-adds including the end-to-end LDAP-UAA sample.

## Changes to whitelist-properties
## Redesigned connectors for PCF

## Working with Databases

Starting with Dataflow 2.x database schema is now managed with a flyway. Skipper has always managed its schema with flyway meaning we now have things working in a same way. This section tries to provide more detailed information how things work with databases.


While we do have a support using same database with Dataflow and Skipper, we highly recommend to use different databases as it will make things much simpler to handle.


We're currently bundling drivers for H2, MariaDB, Postgres and SQL Server. If there is a need to use any other drivers a custom build is needed for both Dataflow and Skipper.


When upgrading to Dataflow 2.0.x and Skipper 2.0.x, migration is done automatically. It is adviced that before attempting to do a migration, Dataflow needs to be in version 1.7.x and Skipper in version 1.1.x.

### Flyway with Dataflow/Skipper
Originally when Skipper's flyway integration were added we didn't rename its schema table and it defaults to `flyway_schema_history`. This created a problem when wanting to run Dataflow in a same schema, thus we had to name that table in Dataflow as `flyway_schema_history_dataflow`. At this time we didn't want to rename this table in a Skipper.

Flyway usually expects an empty database if starting a product first time. However this would not work with a shared database as either Skipper or Dataflow is always started first. We have fixed this by doing a Flyway baselining automatically and then checking if we need to just start from scratch or start doing a real migration from old versions.

### Skipper Schema Changes
On a Skipper side there are no schema changes apart from a changes how `hibernate_sequence` is created as it would be shared with Dataflow if a shared database is used.

### Dataflow Schema Changes
On a Dataflow side schema changes relates to few things. Firstly we are now fully using jpa/hibernate with Dataflow's own tables this some changes had to be done. Secondly as we don't support running Dataflow without skipper anymore this classic mode needs some migrations. Thirdly we started to manage schemas for Spring Cloud Task and Batch.

### Issues

**Can't use MariaDB**

We currently don't support using MariaDB which is slightly strange because we bundle MariaDB jdbc driver. Reason for this is that we had to use MariaDB driver 2.4.0 which is a first driver version reporting database type as `mariadb` if used with a proper mariadb jdbc url. MySQL and MariaDB in their latest versions are not compatible with each others anymore and world is just not fully ready to identify `mysql` and `mariadb` as a different database types. We expect these issues to get fixed in future releases. Possible workaround for this is to do a custom build and downgrade MariaDB driver.