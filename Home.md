![Stylised shield](https://github.com/enarx/enarx.github.io/blob/master/assets/images/enarx-black.svg)

Enarx is an application deployment system enabling applications to run within Trusted Execution Environments (TEEs) without rewriting for particular platforms or SDKs. It handles attestation and delivery into a run-time “Keep” based on WebAssembly, offering developers a wide range of language choices for implementation. Enarx is CPU-architecture independent, enabling the same application code to be deployed across multiple targets, abstracting issues such as cross-compilation and differing attestation mechanisms between hardware vendors. Work is currently underway on AMD SEV and Intel SGX.
## Contents

* [FAQ](https://github.com/enarx/enarx/wiki/Enarx-FAQ) | [Introduction](https://github.com/enarx/enarx/wiki/Enarx-Introduction)

***
**Chat**

Gitter chat [![Gitter](https://badges.gitter.im/enarx/community.svg)](https://gitter.im/enarx/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

IRC: #enarx on [freenode](https://freenode.net/)

**Meetings**

We have daily stand-up meetings at 10:00-10:30 EST (currently 14:00-14:30 GMT, 15:00-15:30 CET), using Bluejeans: [https://bluejeans.com/384678066](https://bluejeans.com/384678066).

Everybody is welcome, please join! :slightly_smiling_face: ([More information about the meetings](https://github.com/enarx/enarx/wiki/How-to-contribute))

**Code of Conduct**

Enarx adheres to the Contributor Covenant code of conduct, which you can read 
[here](https://github.com/enarx/.github/blob/master/CODE_OF_CONDUCT.md).

***
* Architectural
  * [Components](https://github.com/enarx/enarx/wiki/Enarx-components)
  * [SEV architectural](https://github.com/enarx/enarx/wiki/SEV-architectural)
  * [SGX architectural](https://github.com/enarx/enarx/wiki/SGX-architectural)
  * [Trust architecture](https://github.com/enarx/enarx/wiki/Runtime-trust-architecture)
* Process
  * [Enarx process flow](https://github.com/enarx/enarx/wiki/Enarx-process-flow)
* Projects & code (links to github projects external to this wiki)
  * [enarx](https://github.com/enarx)
    * [cipherpipe](https://github.com/enarx/cipherpipe) - Cipherpipe is a wrapper around libc to add the IPPROTO_TLS socket protocol. 
    * [demo](https://github.com/enarx/demo) - A demonstration of running encrypted code in an SEV VM 
    * [flagset](https://github.com/enarx/flagset) - Rust data types and a macro for generating enumeration-based bit flags 
    * [frenetic](https://github.com/enarx/frenetic) -  A library for stackful coroutines with no OS dependencies. 
    * [ketuvim](https://github.com/enarx/ketuvim) - A Safe Rust API for KVM 
    * [sev](https://github.com/enarx/sev) - A Safe Rust API for managing AMD SEV 
    * [sevctl](https://github.com/enarx/sevctl) - A CLI utility for managing AMD SEV 
    * [tlssock](https://github.com/enarx/tlssock) - A library exposing TLS/DTLS sockets using the POSIX networking APIs 
