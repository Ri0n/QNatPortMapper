# QNatPortMapper

An embeddable Qt Core and Network component for TCP and UDP port mappings.
Requires C++17 and Qt 5.12+ or Qt 6. No external protocol libraries or worker
threads. LGPL-2.1-or-later, see COPYING.

## Embedding

Include the pinned sources in your distribution. Use the object target
directly in the application or library that owns the mappings.

```cmake
add_subdirectory(3rdparty/QNatPortMapper)
target_link_libraries(myapp PRIVATE QNatPortMapper::QNatPortMapper)
```

```cpp
auto mapper = new NatPortMapper(this);
auto lease = mapper->map(QAbstractSocket::TcpSocket, 0, server->serverPort(),
                         server->serverAddress(), QStringLiteral("example"));
connect(lease, &NatPortMapping::mapped, this, [lease] {
    qInfo() << lease->externalAddress() << lease->externalPort();
});
connect(server, &QObject::destroyed, lease, &NatPortMapping::unmap);
```

Use a concrete local address and a running event loop. Call map only with
user consent. The returned QObject belongs to the mapper. Connect to error()
for terminal failure. mapped() reports initial success and endpoint changes.
The router may choose another port. unmap() cancels locally and sends a
best-effort deletion. Keep the event loop running for UPnP deletion.
Destruction requests cleanup by default. Only finite leases are requested.
The requested lifetime is 120 seconds. The client checks the granted lifetime
(including UPnP GetSpecificPortMappingEntry), rejects permanent or longer
leases and attempts to revoke them. After a crash, renewal stops. Expiration
depends on the gateway honoring its reported lifetime.

Automatic selection tries PCP MAP, NAT-PMP, then UPnP IGD on IPv4. Discovery
has a bounded retry budget for interactive clients. Explicit denials stop
the attempt. Renewal uses the assigned endpoint and a jittered timer.
A changed default gateway ends the lease at renewal. Recreate mappings
after a network change. There is no background gateway announcement monitor.

Linux desktop and Windows can select a gateway for a private IPv4 interface.
Use setGateway() for a trusted explicit router elsewhere, including IPv6
PCP. UPnP accepts only numeric HTTP endpoints on that gateway, without
redirects, proxies or permanent mappings. HTTP/1.0 responses must use
Content-Length or connection close. Gateways requiring chunked responses,
other hosts or permanent rules are unsupported.

## Tests

```sh
cmake -S . -B build -DQT_DEFAULT_MAJOR_VERSION=6
cmake --build build
ctest --test-dir build --output-on-failure
```

Tests use loopback gateways. The historical qmake demo uses the same sources.
The protocol implementations follow RFC 6887, RFC 6886 and UPnP IGD.
