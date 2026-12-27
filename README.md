# QNatPortMapper

QNatPortMapper is a small Qt library that asks a router to forward incoming
TCP connections or UDP datagrams to a local port. It discovers the external
address and port, renews the mapping while your application needs it and
requests removal when you are done.

For example, a file transfer application listens on `192.168.1.20:5000`.
The router might assign `203.0.113.7:42000`. The application can give that
second address to a peer, and the router forwards incoming connections to
the original listener. The user needs no manual forwarding rule if the
router supports and permits temporary mappings.

Typical uses include direct file transfers (such as SOCKS5 Bytestreams),
gathering candidate addresses for ICE, and hosting a multiplayer game.
Your application owns the sockets, exchanges addresses with peers and
checks connectivity. QNatPortMapper handles the conversation with the router.

The library uses C++17, Qt Core and Qt Network (Qt 5.12+ or Qt 6). It runs
asynchronously on the Qt event loop with no worker threads or external
port mapping libraries.

## Router support

| Protocol | Address family | What the library does |
| --- | --- | --- |
| PCP ([RFC 6887](https://www.rfc-editor.org/rfc/rfc6887)) | IPv4, IPv6 | Uses MAP to request a TCP or UDP mapping and learn the assigned endpoint. |
| NAT-PMP ([RFC 6886](https://www.rfc-editor.org/rfc/rfc6886)) | IPv4 | Queries the external address and requests a port for the selected transport. |
| UPnP IGD | IPv4 | Discovers the gateway via SSDP, requests a mapping over SOAP and reads it back to check ownership and lifetime. |

In automatic mode the library tries PCP first. On IPv4 it can fall back to
NAT-PMP and then UPnP IGD. Retries are bounded. An explicit denial stops
the attempt. If the NAT-PMP allocation reply is lost, the library avoids
creating a second rule through UPnP.

On desktop Linux and Windows, `NatPortMapper::gatewayFor(local)` looks up
the default router for the interface that owns a private IPv4 address.
It returns a null address if no suitable gateway is found. For other
platforms or IPv6 PCP, set a trusted on-link gateway explicitly.
Never take the gateway address from a remote peer.

## Add to a Qt project

Include the sources in your project and link the CMake object target
directly into the executable or library that will use it.

```cmake
add_subdirectory(3rdparty/QNatPortMapper)
target_link_libraries(myapp PRIVATE QNatPortMapper::QNatPortMapper)
```

If both Qt versions are installed, set `QT_DEFAULT_MAJOR_VERSION` to
`5` or `6` before adding the subdirectory.

## Map a listening TCP port

Ask for user consent before exposing a service. Bind the listener to a
specific interface address, such as the computer's LAN address. A wildcard
like `0.0.0.0` does not identify which router to contact.

```cpp
#include <natportmapper.h>
#include <QDebug>
#include <QTcpServer>
#include <QUdpSocket>

NatPortMapping *forwardTcp(QTcpServer *server)
{
    // The caller has already called listen() on a specific local address.
    auto mapper = new NatPortMapper(server);
    auto lease = mapper->map(QAbstractSocket::TcpSocket, 0, server->serverPort(),
                             server->serverAddress(), QStringLiteral("File transfer"));
    QObject::connect(lease, &NatPortMapping::mapped, lease, [lease] {
        qInfo() << "Assigned endpoint" << lease->externalAddress()
                << lease->externalPort() << "via" << lease->method();
    });
    QObject::connect(lease, &NatPortMapping::error, lease, [] {
        qWarning() << "Mapping unavailable or lost";
    });
    return lease;
}
```

The arguments to `map()` are the transport, preferred **external** port,
actual **local** port, local address and a description. Pass zero for the
external port to accept any available port. UPnP tries the local port first
in that case. Always use the returned endpoint, even when you requested a
particular port.

## Map a UDP port

Bind a UDP socket first. TCP and UDP require separate mappings even when
they use the same port number. This example also cancels the lease if the
socket closes while its QObject stays alive.

```cpp
NatPortMapping *forwardUdp(QUdpSocket *socket)
{
    auto mapper = new NatPortMapper(socket);
    auto lease = mapper->map(QAbstractSocket::UdpSocket, 0, socket->localPort(),
                             socket->localAddress(), QStringLiteral("Game session"));
    QObject::connect(socket, &QUdpSocket::stateChanged, lease,
                     [lease](QAbstractSocket::SocketState state) {
        if (state == QAbstractSocket::UnconnectedState)
            lease->unmap();
    });
    return lease; // Connect mapped() and error() as in the TCP example.
}
```

A single mapper can also own multiple leases. To override discovery or
select one protocol, configure it **before** calling `map()`. These settings
apply to subsequent requests only.

```cpp
mapper->setGateway(QHostAddress(QStringLiteral("192.168.1.1")));
mapper->setMethod(NatPortMapping::Pcp);
```

## Lifetime and cleanup

`map()` returns a QObject owned by the mapper. The request starts on the
next event loop turn, so connect signals immediately.

| Signal | Application action |
| --- | --- |
| `mapped()` | Read `externalAddress()` and `externalPort()`. Update peers if the endpoint changes during renewal. |
| `error()` | Stop advertising the endpoint. The request or renewal failed. Call `map()` again for a new attempt. |
| `unmapped()` | Local cancellation is complete. Router deletion is best effort. |

- **While active**, the library requests 120 seconds and schedules renewal
  roughly halfway through the granted lifetime. It rejects permanent leases
  and grants longer than 120 seconds and attempts to revoke them.
- **When finished**, call `lease->unmap()`. This also cancels a pending
  request. In particular, call it when closing a TCP listener that will
  outlive the transfer. The library receives an address and port, so it
  cannot detect a call to `QTcpServer::close()` by itself.
- **On destruction**, deleting the lease or its mapper requests cleanup by
  default. Keep the event loop running long enough for UPnP deletion.
  With a long-lived mapper, use `deleteLater()` on discarded leases to
  reclaim their objects.
- **After a crash**, renewals stop. A router honoring the granted lifetime
  expires the rule within 120 seconds of the last successful grant.
- **After a network change**, recreate mappings for the new interface.
  Automatically selected gateways are checked at renewal. There is no
  background monitor for router announcements.

## Limits and troubleshooting

- A successful mapping describes the selected router. A second NAT,
  carrier-grade NAT or a firewall may still block incoming traffic.
  Test reachability from another network and keep a relay fallback where
  available. The library does not change host firewall rules or relay data.
- For discovery failures, check that the local address belongs to the
  intended interface and that the router allows a supported protocol.
  Use `setMethod()` to try `Pcp`, `NatPmp` or `Upnp` individually.
- UPnP accepts only numeric HTTP endpoints on the selected gateway.
  Redirects, proxies, chunked responses and permanent-only rules are
  unsupported. The response needs a Content-Length or connection close.

## Build and test

With CMake 3.16+ and Qt development packages installed, run the following
from the repository root.

```sh
cmake -S . -B build -DQT_DEFAULT_MAJOR_VERSION=6
cmake --build build
(cd build && ctest --output-on-failure)
```

Tests use simulated gateways on loopback. They exercise protocol fallback,
port conflicts, renewal, cancellation, excessive lifetimes and abrupt client
termination without opening ports on your router. The qmake demo in
`upnp-test.pro` uses the same library sources.

## License

[LGPL-2.1-or-later](COPYING)
