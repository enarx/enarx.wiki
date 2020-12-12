<!-- ![Stylised shield](https://github.com/enarx/enarx.github.io/blob/master/assets/images/enarx-black.svg) -->
<p align="center">
  <img width="460" height="300" alt="Stylised shield Enarx logo" src="https://github.com/enarx/enarx.github.io/blob/master/assets/images/enarx-black.svg">
</p>

## What is Enarx?
Enarx is an application deployment system enabling applications to run within Trusted Execution Environments (TEEs) without rewriting for particular platforms or SDKs. It handles attestation and delivery into a run-time “Keep” based on WebAssembly, offering developers a wide range of language choices for implementation.  
Enarx is CPU-architecture independent, enabling the same application code to be deployed across multiple targets, abstracting issues such as cross-compilation and differing attestation mechanisms between hardware vendors.  
Work is currently underway on AMD SEV and Intel SGX, and we hope to support Intel TDX once we have more details and availability.

### Learning more
* Read the longer [Introduction](https://github.com/enarx/enarx/wiki/Enarx-Introduction)
* Browse the [FAQ](https://github.com/enarx/enarx/wiki/Enarx-FAQ)

## Chat

We are on [Rocket Chat](https://chat.enarx.dev), come talk with us!


## Meetings

We have daily¹ stand-up [meetings](https://github.com/enarx/enarx/wiki/How-to-contribute) at 10:00-10:30 EST (currently 14:00-14:30 GMT, 15:00-15:30 CET), using [Google Meet](https://meet.google.com/nmb-vpdw-cto)

Everybody is welcome, please join! :slightly_smiling_face:

1. On Fridays, many of us do "thinking Fridays" and the meeting is optional.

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
