## Introduction

**TODO:** move guide somewhere else

The goal of this guide is to walk you through the process of writing a Rust PANDA plugin from start to finish. In order to account for a lack of familiarity with the fact one may be learning Rust alongside learning how to write PANDA plugins, this guide will attempt to make heavy use of footnotes and links to relevant concepts which are relevant but not focal. If you want additional information about the overall Rust concepts, look for nearby links. If something is not adequately explained, either directly or via an outlink please make an issue.

## Creating a Plugin

First off in your PANDA source directory, you'll want to find the [`rust_skeleton`](https://github.com/panda-re/panda/tree/dev/panda/plugins/rust_skeleton) folder. The [README](https://github.com/panda-re/panda/blob/dev/panda/plugins/rust_skeleton/README.md) ([permalink](https://github.com/panda-re/panda/blob/272272456171f03bad5ebeb72929bf5cf676346d/panda/plugins/rust_skeleton/README.md)) covers information about the anatomy of a plugin. An except is included below.

### Structure

```
├── Cargo.toml
├── Makefile
├── README.md
└── src
   └── lib.rs
```

* Cargo.toml ([format docs](https://doc.rust-lang.org/cargo/reference/manifest.html)) - The core plugin info. This informs `cargo` how to actually go about building the plugin. It includes the name, dependencies, and features of plugins.
* Makefile - Instructions for how the PANDA build system will build the plugin.
* lib.rs - The main source file of your plugin. Additional source files can be referenced from here.

### Creating From Template

First off, copy the example plugin to a new folder:

```
cp rust_skeleton my_first_plugin
```

Next, we want to add our plugin to the list of plugins to be built. To do that we'll edit [`panda/plugins/config.panda`](https://github.com/panda-re/panda/blob/dev/panda/plugins/config.panda) and add the name of our plugin as a new line:

```diff
mmio_trace
+ my_first_plugin
net
network
osi
```

This allows the PANDA build system to know our plugin exists, but isn't strict necessary for building our plugins. We'll go over how to build our plugin without the PANDA build system later.

Next up we need to edit the name in our Cargo.toml to match:

```toml
[package]
name = "my_first_plugin"
```

### Building

#### Using the PANDA Build System

Assuming your plugin has been added to `config.panda` and the name adjusted according, just building PANDA as normal should do the trick:

```
# Build from within a `build` folder in the PANDA source root
cd build
../build.sh 
```

**Tip:** while testing, use `../build.sh x86_64-softmmu` to only build for a single architecture. (Substitute `x86_64` for `arm`, `i386`, etc as needed)

The resulting plugin binary can be found at `build/x86_64-softmmu/panda/plugins/panda_my_first_plugin.so`.

#### Checking for Errors While Developing

Building the plugin isn't actually tied to the PANDA build system, so we can just run `cargo build`. The result can be found in `target/debug/libmy_first_plugin.so`, however when developing we don't need to actually produce an executable.

Instead we can just check for errors:

```
cargo check
```

However many other great (better) options are available for various workflows:
* [`clippy`](https://github.com/rust-lang/rust-clippy) - a high-quality Rust linter (**highly recommended**, especially for beginners, due to being very good at informing you of methods/features/shortcuts which make your Rust code simpler/more idiomatic)
* [`bacon`](https://github.com/Canop/bacon) - background code checker that live displays rustc/clippy warnings/errors to the terminal in a compact manner
* [`rust-analyzer`](https://rust-analyzer.github.io/manual.html) - IDE support for Rust for anything that supports the Language Server Protocol (VSCode, vim, emacs, etc)

### Testing

Once you've built PANDA we can test our plugin. While we could use our plugin from the command line, it's easier to use pypanda to start.

First up lets make sure we have a recent pypanda installed. Easiest way to accomplish that is to install from source, since that will be up to date to the PANDA we're developing against:

```
cd panda/python/core
python3 setup.py install --user
```

Now lets make a test script:

```python
from pandare import Panda

panda = Panda(generic="x86_64")
panda.load_plugin("my_first_plugin")

@panda.queue_blocking
def run_cmd():
    panda.revert_sync("root")
    panda.run_serial_cmd("echo Hello")
    panda.end_analysis()

panda.run()
```

This script creates an x86_64 Panda instance, loads our plugin, then runs an automation queue for running the bash command `echo Hello` before exiting.

While in this case we didn't particularly need to have the guest do anything, real plugins usually needs something to analyze.

Now let's run it:

```
python3 test.py
```

We should see this output:

```
PANDA[core]:loading required plugin my_first_plugin
PANDA[core]:initializing my_first_plugin
Initialized!
```

#### Troubleshooting

If you see the following in your output:
```
_panda_load_plugin: Assertion `filename != NULL' failed.
```

This means either:

1. Your plugin name was wrong/misspelled
2. Your plugin wasn't built (ensure you've run build.sh, that `config.panda` includes your plugin, and that your plugin Cargo.toml name matches)

### Using PANDA Core Callbacks

TODO

### Arguments

TODO

### Using Built-in Plugins

TODO

### Plugin-to-Plugin APIs

TODO

### Creating Your Own Callback

TODO

### Adding panda-rs Bindings for a Plugin

TODO

### Adding a C API to a Plugin

To expose an API from our Rust plugin we need to:

1. Set the ABI to `extern "C"`
2. Mark the function as `pub`
3. Add the `#[no_mangle]` attribute so that the function symbol is exported as-is

```rust
/// Takes two numbers and returns the sum of them
pub extern "C" fn my_add_api(a: u32, b: u32) -> u32 {
    a + b
}
```

Now you're going to want to install [cbindgen](https://github.com/eqrion/cbindgen), which will allow us to generate C and C++ compatible headers:

```
cargo install cbindgen
```

Next, we need to configure cbindgen. To do so create a file called `cbindgen.toml` in the root of your plugin.

For most, the following configuration should do the trick:

```toml
language = "C"
no_includes = true
after_includes = """// BEGIN_PYPANDA_NEEDS_THIS -- do not delete this comment bc pypanda
// api autogen needs it.  And don't put any compiler directives
// between this and END_PYPANDA_NEEDS_THIS except includes of other
// files in this directory that contain subsections like this one."""
trailer = "// END_PYPANDA_NEEDS_THIS -- do not delete this comment!\n"
```

This configuration:
1. sets the output to be a C header
2. disables the inclusion of unneeded standard headers
3. Adds a prefix/suffix that pypanda will need.

Finally, we run cbindgen to generate our header:

```
cbindgen -o my_first_plugin.h
```

**Tip:** if you utilize doc comments from Rust, the documentation will be included in your C header too:

```c
/**
 * Takes two numbers and returns the sum of them
 */
uint32_t my_add_api(uint32_t a, uint32_t b);
```

### Adding a Python API for a Plugin

#### Python/PANDA C FFI

In order to interact with the C interface of our plugin from python we need to do two things:

1. Include marker comments in our C header (if you followed the "Adding a C API" section, you've already done this)
2. Declare the header to pypanda to be included into the definitions declared when opening the plugin shared library

To do the latter, we can add the following line to [`panda/python/core/create_panda_datatypes.py`](https://github.com/panda-re/panda/blob/272272456171f03bad5ebeb72929bf5cf676346d/panda/python/core/create_panda_datatypes.py#L387):

```python
create_pypanda_header("%s/%s" % (PLUGINS_DIR+"/my_first_plugin", "my_first_plugin.h"))
```

Then we can re-install pypanda and our header definition will be included.

#### Prototyping

To start, let's try calling our plugin from pypanda:

```python
a = 3
b = 4

a_ffi = panda.ffi.cast("uint32_t", a)
b_ffi = panda.ffi.cast("uint32_t", b)
result = panda.plugins["my_first_plugin"].my_add_api(a_ffi, b_ffi)

print(result)
```

There's a lot going on here so lets break it down:

* `panda.ffi` is the panda-provided copy of the python [`cffi` library](https://cffi.readthedocs.io/)
  * We use `panda.ffi.cast` to convert into C-compatible types that we can pass. Failure to properly cast will result in hard-to-debug segfaults, so try and be careful. When in doubt, add a cast.
* `panda.plugins` is a python object we can use to load/access the ffi bridge for a given plugin/shared object.
  * If a plugin has not already been loaded it will be loaded on access
  * If a plugin has already been loaded, the existing handle will be used

Since we've already given pypanda our headers, we don't need to provide any definition in our python code itself.

##### Prototyping PANDA Methods to Upstream

If you're working on an API for a plugin in mainline PANDA, you'll likely want to add the API to the `Panda` object (or a parent class of it) at some point.

To gradually move our raw FFI code over to a high-level method, we can use the following function decorator:

```python
def extend_class(cls):
    return lambda f: (setattr(cls, f.__name__, f) or f)
```

From here we can extend the existing `Panda` class with new methods from within our prototype script:

```python
@extend_class(Panda)
def add(self, a: int, b: int):
    a_ffi = self.ffi.cast("uint32_t", a)
    b_ffi = self.ffi.cast("uint32_t", b)
    result = self.plugins["my_first_plugin"].my_add_api(a_ffi, b_ffi)

    return result
```

We move our raw FFI into a function, add a `self` parameter (and replace all usages of `panda` with `self`), use the `@extend_class(Panda)` to add the function as a method to the `Panda` class.

Then we can test our method:

```python
panda = Panda(...)
# ...
print(panda.add(1, 2))
```

#### Adding to PANDA Proper

TODO
