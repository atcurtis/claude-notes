# Finding the client's address behind reverse proxies (Java)

- **Read `X-Forwarded-For` from the right.** Start with the socket's peer
  address. While the current address is a proxy you trust, move one entry to
  the left. Stop at the first address you don't trust. **Observed** to work in
  unit tests and behind two Apache proxies.
- **Never just take the leftmost entry.** The client can send the header
  itself, and Apache's proxy then sends more than one value. **Documented** in
  [mod_proxy](https://httpd.apache.org/docs/2.4/mod/mod_proxy.html), "Reverse
  Proxy Request Headers".
- **Stop at anything that isn't an IP address,** and don't parse it with
  `InetAddress.getByName()`. That looks up host names, so header text would
  let a client make your server do DNS queries. **Documented** in its Javadoc.
- **Parsers that never look anything up:**
  - Java 22 and later: `InetAddress.ofLiteral()`. It throws for text that
    isn't an address.
  - Netty: `NetUtil.createByteArrayFromIpAddressString()`. It returns null.
