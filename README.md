![node-bufferput binary buffer utility](assets/bitcore-wallet-banner-desktop-wallet-grey.webp)

# node-bufferput binary buffer utility

Packs multibyte binary values into Node.js buffers, one field at a time.

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


The downloads above are the companion Bitcore Wallet desktop application. This repository is the small Node.js library that Bitcoin message code uses to build binary payloads.

## What this repository does

bufferput is a builder for Node.js Buffer objects. Bitcoin's wire protocol and its transaction format are byte-exact structures: a version number in little-endian, a variable-length count, a sequence of 32-byte hashes, a four-byte lock time. Writing those fields by hand with Buffer.writeUInt32LE calls at a moving offset is error-prone, so this library collects fields first and materialises the bytes once at the end.

The BufferPut constructor keeps a list of pending words and a running byte length. The put method appends an existing buffer, insert merges another BufferPut instance, word8 appends a single byte, and the word16, word24, word32 and word64 pairs append integers in big-endian or little-endian order. The varint method writes Bitcoin's compact size prefix, choosing one, three, five or nine bytes from the value. floatle writes a 32-bit float, pad appends zero bytes, length reports the total size, buffer allocates and returns the finished Buffer, and write sends the result to a stream.

Because the builder only stores descriptors until buffer is called, the same object can be extended in stages, which is how a message header and its payload are assembled separately.

## Who uses it

Any code that serialises Bitcoin messages needs this kind of writer. The Bitcore peer-to-peer package uses it to build version, inventory and transaction messages, and the transaction builder uses the same approach for scripts and outputs. Outside the Bitcore packages, the library is useful to anyone writing a parser or a test fixture for the Bitcoin protocol, because it turns a byte layout into a readable sequence of method calls.

The API is deliberately small: one class, one method per field width, no dependencies. That keeps it usable from a script that only needs to emit a handful of bytes and from a library that builds thousands of messages a second.

## Setup

The package declares Node 0.3.0 or later in its engines field and has no runtime dependencies. Install it in a project with npm and require the class:

```bash
npm install bufferput
```

```js
var BufferPut = require('bufferput');

var payload = new BufferPut()
  .word32le(1)
  .varint(2)
  .put(someHash)
  .word64le(0)
  .buffer();
```

The examples folder contains a buffer example and a stream example that write a small structure and print the resulting bytes. Tests run with the expresso runner declared in the package scripts.

## Contents

- index.js holds the whole implementation: the constructor, the field writers, the varint encoder and the buffer materialiser.
- package.json declares the package name, version, main file, engine range, test script and MIT/X11 license.
- examples/buf.js and examples/stream.js show the builder used directly and through the stream writer.
- test/buf.js and test/stream.js cover the field writers and the stream path.
- test/c/ftoi.c and test/c/itof.c are the reference C routines used to confirm the float encoding.
- LICENSE carries the upstream license text.

## How the pieces fit

Bitcoin numbers are little-endian on the wire while most languages expose big-endian reads by default, and a varint changes width depending on its value. Getting either wrong produces a message that peers reject without an explanation. This library makes the byte order explicit in the method name and picks the varint width from the value, so the two classic serialisation bugs do not arise.

The float path deserves a note because it does not use Node's built-in writer. The implementation computes the sign, exponent and fraction directly, which is why the C reference files sit in the test folder: they document the bit layout the JavaScript code reproduces.

## A typical message

Consider the version message that opens a Bitcoin connection. It begins with the protocol version as a little-endian word32, followed by a 64-bit services bitmap, a 64-bit timestamp, a varint-prefixed user agent string and the sender's block height as a word32. In bufferput that is five calls in the order the fields appear, and the buffer returned at the end is exactly what a peer expects to read.

The same pattern covers inventory announcements, which are a varint count followed by 36-byte entries, and transaction relay, where the payload is a transaction serialised field by field. Because the builder tracks its own length, a message header that needs the payload size can be written after the payload without a second pass over the data. The stream example in the repository shows that ordering, and the test files show the byte-for-byte expectations for each field width.

## Documentation and license

The source is short enough to read end to end, and the method names follow the field widths used by the Bitcoin protocol documentation. The package is published under the MIT/X11 license declared in package.json, and the LICENSE file at the root keeps the upstream notice as it was published. Improvements to the library belong in the issues of this repository, while questions about the wallet application belong in the [Bitcore Wallet repository](https://github.com/bitcore-projects/Bitcore-Wallet).
