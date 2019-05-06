Building
--------

After the initial 0.1 release, binaries will be built and distributed via CI. But before then, you're going to want to build from source. In order to build from source, you're going to need a Rust compiler. See [rustup.rs](https://rustup.rs) to find out how to install Rust. When your compiler is ready to go, grab a copy of the source, navigate to its root, and type:

```
$ cargo build --release
```

If it's not clear, `--release` produces an optimized build without debugging symbols, so remove that part if that's not what you want.

Configuration
-------------

[TODO: config file format]

Deployment
----------

Make sure the server is running from a location that your computer can reach, since your editor extensions will be trying to contact this server. If you're just running this for yourself, going through localhost should do the trick. Otherwise, make sure at least the API is reachable.