---
title: Published works
description: Talks, research papers, open source contributions, patents and interviews by Azeem Jiva on Java, HotSpot and platform performance.
hide:
  - navigation
---

# Published works { .jiva-work }

Talks, research and code from my work on the JVM and distributed systems. For a closer look at the engineering decisions, [read my essays](writing/index.md).

## Presentations

- *Micronaut webinar · 2020*
  [Reducing Latencies with Micronaut and Amazon Corretto](https://www.youtube.com/watch?v=0pDgMhawuJE)
  Álvaro Sánchez-Mariscal and I cover Corretto, the Shenandoah collector and latency in a live demo. [Webinar slides and outline](https://micronaut.io/2020/10/30/webinar-reducing-latencies-with-micronaut-and-amazon-corretto/)

- *J4K · 2020*
  [Dockerized JVM on ARM64](https://www.youtube.com/watch?v=naz4LMS7U58)
  Running a Java virtual machine in a container on 64-bit Arm hardware.

- *AWS · 2020*
  [COBOL to Java, episode 5](https://pages.awscloud.com/cobol-to-java-video-series.html)
  I joined Richard Boyd and the series hosts to discuss optimizing a serverless Java application and using the AWS CDK for Java.

- *Jazoon · 2009*
  **How Badly Written Optimizations Can Undo Automatic JVM Benefits**
  How a hand-tuned change can get in the way of an optimization the JVM already knows how to make.

- *Slides · 2008*
  [Virtualizing a Virtual Machine](https://www.slideshare.net/slideshow/virtualizing-a-virtual-machine-presentation/878500)
  What happens when the JVM itself runs inside a virtual machine?

## Papers

- *PLC · 2005*
  [Compilation Scheduling for the Java Virtual Machine](https://www.researchgate.net/publication/221271112_Compilation_Scheduling_for_the_Java_Virtual_Machine)
  Robert Chun and I studied when a JVM should spend time compiling code. Published in the proceedings of the International Conference on Programming Languages and Compilers, pp. 187–193.

## Open Source Contributions { #opensource-contributions }

- *HotSpot*
  [OpenJDK](https://github.com/openjdk/jdk/tree/master/src/hotspot)
  At Sun and AMD, I contributed to the HotSpot JVM compiler. My focus was how Java code becomes native machine code.

- *Apache Spark · 2016*
  [Spark 2.0 · Parsing numbers without boxing](https://github.com/apache/spark/commit/de6e633420aba1fe5d806a2725a95e610699ae7d)
  I updated Spark’s interval parsing to use primitive values directly, avoiding a round trip through a boxed Long. [Spark 2.0 release notes](https://spark.apache.org/releases/spark-release-2-0-0.html)

- *ICPE · 2013*
  [SPECsip Infrastructure and Application Benchmarks](https://research.spec.org/icpe_proceedings/2013/proceedings/p425.pdf)
  I co-authored the paper describing how to measure the performance of Session Initiation Protocol infrastructure and applications. [ACM record](https://doi.org/10.1145/2479871.2479938)

- *SPECjvm2008 · 2008*
  [Compress benchmark](https://www.spec.org/jvm2008/docs/benchmarks/compress.html)
  Evgeniya Maenkova and I ported Compress to SPECjvm2008. It compresses data from real files using a variant of the Lempel–Ziv–Welch algorithm.

## Patents

- *US 8,782,622 · Granted 2014*
  [Optimistic Selection of Best Performing Generated Code of Multiple ISA Systems](https://patents.google.com/patent/US8782622B2/en)
  A way to select among versions of generated code for systems with different instruction sets.

- *US 8,301,672 · Granted 2012*
  [GPU-Assisted Garbage Collection](https://patents.google.com/patent/US8301672B2/en)
  Gary Frost and I described how a second processor could help identify memory to reclaim. [Revisiting the design](writing/gpu-gc.md)

## Interviews

- *The Java Posse · 2009*
  [Episode 243 · Interview with AMD Java Labs (MP3)](https://traffic.libsyn.com/secure/dickwall/JavaPosse243.mp3?dest-id=5420680)
  Ben Pollan, Gary Frost and I joined the show to talk about JVM performance, multicore processors and developer tools.
