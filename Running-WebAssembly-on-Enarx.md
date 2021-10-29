> ⚠️ **Note:** a new version of this documentation is available at: https://enarx.dev/docs/Installation/Wasm

Enarx provides a [WebAssembly](https://webassembly.org/) runtime, based on wasmtime, offering developers a wide range of language choices for implementation, including Rust, C, C++, C#, Go, Java, Python and Haskell.

Let's use Rust for our first example. The following command creates a _"Hello World"_ boilerplate:

`cargo new hello-world`

Navigate to this new directory and you'll find a Rust implementation of _"Hello World_":

`cd hello-world`

Next, let's compile this to WebAssembly:

`rustup target add wasm32-wasi`

`cargo wasi build --release`

You should now find that a _.wasm_ file was created at:

`{path-to-hello-world}/target/wasm32-wasi/release/hello-world.wasm`

Finally, let's run this _.wasm_ file on Enarx. Navigate back to the Enarx directory and run the following command:

`{path-to-enarx}/target/release/enarx exec 3< {path-to-hello-world}/target/wasm32-wasi/release/hello-world.wasm`

Congratulations, you are now running WebAssembly on Enarx!
