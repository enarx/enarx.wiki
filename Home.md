<!-- ![Stylised shield](https://github.com/enarx/enarx.github.io/blob/master/assets/images/enarx-black.svg) -->
<p align="center">
  <img width="460" height="300" alt="Stylised shield Enarx logo" src="https://github.com/enarx/enarx.github.io/blob/master/assets/images/enarx-black.svg">
</p>

# Enarx

## Introduction

Enarx allows you to run applications on hosts (computers) you don't trust, using hardware-based Trusted Execution Environments (TEEs) such as Intel's SGX, AMD's SEV and Arm's (upcoming) Realms. Even if the computer you're running your application on is compromised, or its administrator is malicious, your application is safe within an Enarx "Keep". No-one can look in, and no-one can change it - both the application and its data are protected.

* Read the longer [Introduction](https://github.com/enarx/enarx/wiki/Enarx-Introduction)
* Browse the [FAQ](https://github.com/enarx/enarx/wiki/Enarx-FAQ)

## Running Applications

Information about building and running applications is available at the [Enarx GitHub repository](https://github.com/enarx/enarx)


## Chat

We are on [Rocket Chat](https://chat.enarx.dev), come talk with us!


## Meetings

We have daily [meetings](https://github.com/enarx/enarx/wiki/How-to-contribute) at 10:00-10:30 EST (currently 15:00-15:30 GMT, 16:00-16:30 CET), using [Jitsi Meet](https://meet.jit.si/EnarxDaily).

Everybody is welcome, please join! :slightly_smiling_face:

## How to Contribute?

Ready to dive in? Learn [how to
contribute](https://github.com/enarx/enarx/wiki/How-to-contribute) on the wiki.


## Authors

See the list of [people](https://github.com/orgs/enarx/people) who participate in this project.

## License

This project is licensed under the Apache 2.0 license - see the
[LICENSE](https://github.com/enarx/enarxLICENSE) file for details

## Sponsors

Enarx would not be possible without the support of its [sponsors](https://github.com/enarx/enarx/wiki/Sponsors). Many thanks to
all who contribute to the long term success of this project!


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
