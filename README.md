# hlasm-http

Learning networking in mainframe assembler - because why not?

This is an HTTP/1.1 client written in HLASM (High Level Assembler) for z390. It's a learning project to understand how TCP sockets work at the lowest level.

## What it does

- Opens a TCP connection to a server
- Sends an HTTP GET request
- Receives the response
- Closes the connection

## Known Issues

- **EBCDIC/ASCII**: The request is currently sent in EBCDIC encoding. Real-world HTTP expects ASCII. A translate table is needed for proper ASCII output. For now, it works with the z390 emulator's TCPIO but external servers will see gibberish.

## Requirements

- [z390](http://www.z390.org/) portable mainframe assembler/emulator
- A local HTTP server for testing (e.g., `python -m http.server 3000`)

## Building & Running

```bash
# Start a local test server
python -m http.server 3000

# In another terminal, assemble and run
cd hlasm-http
C:\path\to\z390\bat\ASMLG.BAT HTTP @HTTP
```

You should see:
```
We are connecting!.....
Connection successful!.....
Request sent!.....
Response received!.....
```

## What I learned

- z390 TCPIO macro for TCP socket operations
- HLASM register conventions (R13=save area, R14=return, R15=RC)
- Mainframe macros abstract away complexity (like TCPIO wrapping SVC calls)
- EBCDIC vs ASCII is a real problem when talking to the outside world
- Port numbers must be < 4096 due to LA instruction limits

## Future ideas

- [ ] EBCDIC to ASCII translation
- [ ] Parse HTTP response status code
- [ ] Print response body
- [ ] Dynamic URL from PARM
- [ ] POST requests with body

## License

Apache 2.0
