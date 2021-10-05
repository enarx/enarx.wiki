<!-- ![Stylised shield](https://github.com/enarx/enarx.github.io/blob/master/assets/images/enarx-black.svg) -->
<p align="center">
  <img width="460" height="300" alt="Stylised shield Enarx logo" src="https://github.com/enarx/enarx.github.io/blob/master/assets/images/enarx-black.svg">
</p>

# Enarx

## Introduction

Enarx allows you to run applications on hosts (computers) you don't trust, using hardware-based Trusted Execution Environments (TEEs) such as Intel's SGX, AMD's SEV and Arm's (upcoming) Realms. Even if the computer you're running your application on is compromised, or its administrator is malicious, your application is safe within an Enarx "Keep". No-one can look in, and no-one can change it - both the application and its data are protected.

With Enarx, you don't need write your application in a special programming 
language or write it in a particular way with proprietary SDKs and APIs: we 
provide support for the (W3C) industry standard WebAssembly, so you can
easily create applications from many different existing languages (such
as Java, C, C++, Go, Rust, C#...). Neither does your application need to
know about _attestation_ (checking that it's really running in a safe
environment): Enarx deals with all of that, and won't let your application
run (it won't even load it) if the TEE offered is not cryptographically
verified.

You also don't need to worry about creating different versions of your 
application for different hardware (Intel, AMD, Arm) - a single version works
on systems running any of them.

The most obvious use for Enarx is in the public cloud (because it allows you
to deploy applications which would normally be too sensitive to trust to 
Cloud Service Providers - CSPs), but you use it on private clouds, private
data centres, Edge deployments - wherever you want.

We aim to provide the difficult pieces between your application and the 
hardware, giving you an audited, open source environment which is simple
to use and probably as secure as it can be.

## A more technical introduction

Enarx is an application deployment system enabling applications to run within Trusted Execution Environments (TEEs) without rewriting for particular platforms or SDKs. It handles attestation and delivery into a run-time “Keep” based on WebAssembly, offering developers a wide range of language choices for implementation.

Enarx is CPU-architecture independent, enabling the same application code to be deployed across multiple targets, abstracting issues such as cross-compilation and differing attestation mechanisms between hardware vendors. Work is currently underway on AMD SEV and Intel SGX, and we hope to support Intel TDX once we have more details and availability.

We've known for a long time that we need encryption for data at rest and in
transit: Enarx helps you do encryption for data as well as algorithms in use.

* Read the longer [Introduction](https://github.com/enarx/enarx/wiki/Enarx-Introduction)
* Browse the [FAQ](https://github.com/enarx/enarx/wiki/Enarx-FAQ)

## Project aim
The aim of the Enarx project is to create a way to allow easy deployment of
applications using Trusted Execution Environments (TEEs) across multiple
platforms, with strong security properties.


Deployed workloads should be:
* Confidentiality protected from the host and from other workloads
* Integrity protected from the host and from other workloads
* Cryptographically attested at every instance deployment
* Platform-agnostic at deployment time
  * able to run on multiple silicon architectures without recompilation
  * able to run on any cloud, Edge or other environment which provides
     appropriate hardware 
* Language-agnostic at development time
  * able to be written in multiple languages and compiled to a single package

The mechanism itself should be capable of being FIPS-certified.

## Chat

We are on [Rocket Chat](https://chat.enarx.dev), come talk with us!


## Meetings

We have daily [meetings](https://github.com/enarx/enarx/wiki/How-to-contribute) at 10:00-10:30 EST (currently 15:00-15:30 GMT, 16:00-16:30 CET), using [Jitsi Meet](https://meet.jit.si/EnarxDaily).

Everybody is welcome, please join! :slightly_smiling_face:


## Code of Conduct

Enarx adheres to the Contributor Covenant code of conduct, which you can read 
[here](https://github.com/enarx/.github/blob/master/CODE_OF_CONDUCT.md).

## Where to next?
Some wiki pages of interest:
* Architectural
  * [Components](https://github.com/enarx/enarx/wiki/Enarx-components)
  * [SEV architectural](https://github.com/enarx/enarx/wiki/SEV-architectural)
  * [SGX architectural](https://github.com/enarx/enarx/wiki/SGX-architectural)
  * [Trust architecture](https://github.com/enarx/enarx/wiki/Runtime-trust-architecture)
* Process
  * [Enarx process flow](https://github.com/enarx/enarx/wiki/Enarx-process-flow)
* [How to contribute to Enarx](https://github.com/enarx/enarx/wiki/How-to-contribute)
  * [How to contribute code](https://github.com/enarx/enarx/wiki/How-to-contribute-code)

Enarx projects & code (links to Github repos external to this wiki)
  * [enarx](https://github.com/enarx)
    * [cipherpipe](https://github.com/enarx/cipherpipe) - Cipherpipe is a wrapper around libc to add the IPPROTO_TLS socket protocol. 
    * [demo](https://github.com/enarx/demo) - A demonstration of running encrypted code in an SEV VM 
    * [flagset](https://github.com/enarx/flagset) - Rust data types and a macro for generating enumeration-based bit flags 
    * [frenetic](https://github.com/enarx/frenetic) -  A library for stackful coroutines with no OS dependencies. 
    * [ketuvim](https://github.com/enarx/ketuvim) - A Safe Rust API for KVM 
    * [sev](https://github.com/enarx/sev) - A Safe Rust API for managing AMD SEV 
    * [sevctl](https://github.com/enarx/sevctl) - A CLI utility for managing AMD SEV 
    * [tlssock](https://github.com/enarx/tlssock) - A library exposing TLS/DTLS sockets using the POSIX networking APIs 
