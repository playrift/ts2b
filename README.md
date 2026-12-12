<p align="center">
  <img src=".github/rift-r.png" alt="Rift logo" width="160">
</p>

<h1 align="center">ts2b</h1>

<p align="center">The native assembler for the ts2 compiler.</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@playrift/ts2b-darwin-arm64">npm</a> //
  <a href="https://playrift.co/docs/ts2/">Docs</a> //
  <a href="https://playrift.co">Website</a>
</p>

<p align="center">
  <a href="https://discord.playrift.co"><img src=".github/discord.svg" alt="Join us on Discord" width="224"></a>
</p>

**ts2b** is a small native executable that assembles the scripts the
[ts2 compiler](https://www.npmjs.com/package/@playrift/ts2-compiler) produces into the bytecode the
[Rift](https://playrift.co) game client runs. It ships as one npm package per platform.

**You don't install these packages yourself.** `@playrift/ts2-compiler` lists all five as optional dependencies, so
npm installs the one for your platform automatically and skips the others:

```sh
npm install --save-dev @playrift/ts2-compiler
```

This repository publishes the ts2b release notes. The packages are on npm:

| Package | Platform |
| --- | --- |
| [`@playrift/ts2b-darwin-arm64`](https://www.npmjs.com/package/@playrift/ts2b-darwin-arm64) | macOS, Apple silicon |
| [`@playrift/ts2b-darwin-x64`](https://www.npmjs.com/package/@playrift/ts2b-darwin-x64) | macOS, Intel |
| [`@playrift/ts2b-linux-x64`](https://www.npmjs.com/package/@playrift/ts2b-linux-x64) | Linux x64 |
| [`@playrift/ts2b-linux-arm64`](https://www.npmjs.com/package/@playrift/ts2b-linux-arm64) | Linux arm64 |
| [`@playrift/ts2b-win32-x64`](https://www.npmjs.com/package/@playrift/ts2b-win32-x64) | Windows x64 |

Each package holds one file, `bin/ts2b` (`bin/ts2b.exe` on Windows), and needs nothing else installed: no Java, no
Node for the executable itself.

## Which ts2b goes with which compiler

Each `@playrift/ts2-compiler` release pins an exact ts2b version, and is built and tested with that version.
Each [release](../../releases) here names the compiler versions that use it.

## Documentation

- [Getting started with ts2](https://playrift.co/docs/ts2/)
- [The `ts2` command](https://playrift.co/docs/ts2/reference/cli/)

## License

Free to use in Rift games; no redistribution. See each package's `LICENSE.txt`.

## Support

Questions, feedback and bug reports: [join us on Discord](https://discord.playrift.co).
