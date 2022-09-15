## Deployment ##

**[Flagger](https://flagger.app/)** is a progressive delivery tool that automates the release process for applications running on Kubernetes. Canary, A/B testing, Blue/Green

**[Helm](https://helm.sh/)** helps to manage: define, install, and upgrade even complex Kubernetes applications via packages called Charts. Chart is a collection of files that describe a set of Kubernetes resources, a simple pod or a complex web stack.

**[Mittens](https://github.com/ExpediaGroup/mittens)** is a tool that can be used to warm up an http application over REST or gRPC.

**[Skaffold](https://skaffold.dev/docs/)** is a command-line tool that facilitates continuous development for Kubernetes-native applications. It handles the workflow for building, pushing, and deploying your application to your local or remote cluster.

**[Tilt](https://tilt.dev/)** powers multi-service development and makes sure they behave. Useful for Docker and Kubernetes. Change your code -> Tilt updates, build image and deploy -> Check errors and logs

## Design ##

**[Excalidraw](https://excalidraw.com/)**: is an online, free virtual collaborative whiteboard tool that lets you easily sketch diagrams that have a hand-drawn feel to them.

**[Gliffy](https://www.gliffy.com/)**: is an online Atlassian software for diagramming (UML, Network, Flowchart, AWS architecture). NOT free.

## Java ##

**[Google Guice](https://github.com/google/guice)** is a framework that helps you to use the dependency injection (DI) pattern.

**[GraalVM](https://www.graalvm.org/docs)** offers a comprehensive ecosystem supporting a large set of languages (JVM-based languages, and also to other programming languages such as JavaScript). It supports ahead-of-time compilation of Java applications for fast startup and low memory footprint.

**[Jersey](https://eclipse-ee4j.github.io/jersey/)** is a REST framework that provides a JAX-RS implementation by Eclipse.

**[Quarkus](Link URL)** promises to deliver small artifacts, extremely fast boot time, and lower time-to-first-request. When combined with GraalVM, Quarkus will compile ahead-of-time (AOT).

## Logging, Monitoring, Tracing ## - [the Google way](https://landing.google.com/sre/sre-book/chapters/monitoring-distributed-systems/)

**[GCeasy](https://www.gceasy.io/)** is a machine learning guided Garbage collection log analysis tool. It auto-detects problems in the JVM & Android GC logs and recommends solutions to it.

**[Graphite](https://graphiteapp.org/)** is a monitoring tool which uses push-based model (push to a remote collector).

**[Haystack](https://expediadotcom.github.io/haystack/)** is an Expedia-backed open source distributed tracing project.

**[Istio](https://istio.io/docs/concepts/what-is-istio/)** is a service mesh, it is used to:

* Automatic load balancing and rate limiting
* Fine-grained control of traffic: routing rules, retries, failovers, and fault injection.
* Automatic metrics, logs, and traces for all traffic within a cluster, including cluster ingress and egress.
* Secure service-to-service communication in a cluster with strong identity-based authentication and authorization.
* A/B testing, canary rollouts.

**[Kiali](https://kiali.io/)** is an observability console for Istio with service mesh configuration capabilities. It provides detailed metrics, and a basic Grafana integration is available for advanced queries.

**[Linkerd](https://linkerd.io/)** is a service mesh for Kubernetes. It makes running services easier and safer by giving you runtime debugging, observability, reliability, and security—all without requiring any changes to your code.

**[NGINX](https://www.nginx.com/blog/what-is-a-service-mesh/)** is a service mesh like **Istio**.

**[Pinpoint](https://github.com/naver/pinpoint)** is an APM (Application Performance Management) tool. It traces transaction flows between components in a distributed systems and provides information (CPU, Memory) about servers.

**[Prometheus](https://prometheus.io/)** is a multi-dimensional (metric name and a set of key-value pairs), pull-style monitoring (it will call your endpoint) metric system.

**[Zipkin](https://zipkin.io/)** is a distributed tracing system. It helps gather timing data needed to troubleshoot latency problems in service architectures.

## Testing ##

**[JBehave](https://jbehave.org/)** is a BDD framework for acceptance or REST API testing.

**[PITest](http://pitest.org/)** is a mutation testing library.

**[REST Assured](http://rest-assured.io/)** is for testing and validating REST APIs and Java services which provide XML or JSON responses.

## Versioning ##

**[Git](https://git-scm.com)** is a free and open source distributed version control system, it helps to manage code changes. Local repositories are exact copies of the central repository with the entire history of changes.

**[GitHub](https://github.com/)** is a Git repository hosting platform, but it adds many of its own features. It provides a Web-based graphical interface, Wikis, issue tracking, PRs.

**[SVN](https://subversion.apache.org/)** Subversion is an open source, centralized version control system. All files and historical data are stored on a central server and developers commit their changes directly to that central server repository. Single point of failure.