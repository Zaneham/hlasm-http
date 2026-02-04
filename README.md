# hlasm-http

HTTP/1.1 client written in HLASM for z390.

## Requirements

- [z390](http://www.z390.org/) portable mainframe assembler/emulator
- z390 TCPIO support enabled

## Usage

```
ez390 HTTP PARM='GET http://example.com/'
```

## Features

- [ ] HTTP GET requests
- [ ] Response status parsing
- [ ] Header parsing
- [ ] Body extraction to SYSOUT

## Building

```
mz390 HTTP
lz390 HTTP
ez390 HTTP
```

## License

Apache 2.0
