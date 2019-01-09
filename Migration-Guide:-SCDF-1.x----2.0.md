This document is a means to guide you with the migration from Spring Cloud Data Flow 1.x to the 2.0 release. 

# General

The primary motivation for the v2.0 major release is to bring the foundation up-to-date with Spring Boot and Spring Cloud's latest stack (v2.1), and likewise to also bring JDK 9, JDK 10, and JDK 11 compatibility.

**Spring Cloud Data Flow v2.0 _requires_ Java 8 or later**. Java 6 and Java 7 are no longer supported.

# Highlights

Following are the important themes to pay attention to when switching over from v1.x to v2.0.

- Single-server for all the supported platforms
- Classic mode is deprecated
- Analytics component moved to a standalone application
- Deprecating Metrics Collector in favor of Micrometer 
- Changes to whitelist-properties
- Property configuration changes for Kubernetes
- Redesigned connectors for PCF

## Single-server for all the supported platforms
## Classic-mode is deprecated
## Analytics component moved to a standalone application
## Metrics Collector is deprecated in favor of Micrometer 
## Changes to whitelist-properties
## Configuration property formatting changes
## Configuration property changes for Kubernetes
## Redesigned connectors for PCF

