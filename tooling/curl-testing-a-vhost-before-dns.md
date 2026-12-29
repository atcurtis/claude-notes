# Testing an HTTPS server before its DNS changes

- **Use `--resolve`, not the bare IP address:**

  ```
  curl --resolve www.example.com:443:192.0.2.10 https://www.example.com/
  ```

  This sends the right name, so you get the right virtual host and the
  certificate is checked properly. With `https://192.0.2.10/`, the certificate
  check fails, because it's for the name (**observed** with Apache 2.4).
- **Give one `--resolve` for each port.** To follow a redirect from HTTP you
  need one for port 80 and one for 443. **Documented** in
  [curl's manual](https://curl.se/docs/manpage.html).

## Testing a WebSocket upgrade by hand

- **Add `--http1.1`.** Otherwise curl may choose HTTP/2, which has no `Upgrade`
  header, and the server answers 400 (**observed**). HTTP/2 forbids the header
  (**documented** in RFC 9113, section 8.2.2) and starts WebSockets in another
  way (RFC 8441).
- **After `101 Switching Protocols`, curl just waits.** That's success, not a
  hang (**observed**). Add `--max-time 5` in a script.

```
curl -i --http1.1 --max-time 5 --resolve www.example.com:443:192.0.2.10 \
  -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
  https://www.example.com/socket
```
