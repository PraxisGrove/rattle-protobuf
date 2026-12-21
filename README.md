# rattle-protobuf

Zero-panic **Protocol Buffers v3 (Proto3)** binary wire encoder/decoder and **gRPC 5-byte Length-Prefixed-Message** streaming framer written in pure Rattle (`x86_64-linux`, Bazel `9.3.1`).

## Features

- **LEB128 Varint & ZigZag**: Overflow-checked 64-bit LEB128 varints and signed `sint32` / `sint64` ZigZag codecs.
- **Zero-Copy `ProtoReader` & `ProtoWriter`**: Supports scalar varints, `fixed32`/`fixed64`, `float`/`double`, `string`/`bytes`, nested embedded sub-messages, and packed repeated fields.
- **gRPC Framing (`encode_grpc_frame` & `GrpcDeframer`)**: Streaming 5-byte gRPC frame parser (`1B compressed_flag + 4B big-endian length`) with bounded message size enforcement.
