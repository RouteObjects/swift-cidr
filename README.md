<h1 align="left">
  <img src="Documentation/Assets/swift-cidr-icon.png" alt="swift-cidr icon" width="75" height="75" valign="middle">
  &nbsp;CIDR
</h1>

[![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2FRouteObjects%2Fswift-cidr%2Fbadge%3Ftype%3Dswift-versions)](https://swiftpackageindex.com/RouteObjects/swift-cidr)
[![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2FRouteObjects%2Fswift-cidr%2Fbadge%3Ftype%3Dplatforms)](https://swiftpackageindex.com/RouteObjects/swift-cidr)

`CIDR` provides value-semantic Swift types for classless Internet Protocol
addressing and related routing identifiers: addresses, prefix lengths, networks,
exact address ranges and coverage sets, endpoints, and Autonomous System numbers
that need stable modeling across routing, addressing, policy, validation,
configuration, server, and POSIX boundaries.

Although an Autonomous System number is not a CIDR prefix, it is a foundational
Internet routing identifier. Inter-domain routing operates between autonomous
systems, and AS numbers are used alongside IP prefixes throughout BGP, RPKI ROAs,
RPSL, IRR queries, route-origin validation, and routing policy—not BGP alone.
`swift-cidr` therefore owns the protocol-neutral numeric `AutonomousSystemNumber`
value, while higher-level packages own contextual syntax and behavior. For
example, `swift-rpsl` owns `AS`-prefixed forms, AS expressions, sets, references,
and policy semantics.

**Progressive disclosure.** Many apps only need `IPv4Address` / `IPv6Address`.
Infrastructure work adds `PrefixLength`, `IPNetwork`, blocks, selectors, ASN, and
mixed-family types. You do not need the full surface on day one—see
[DESIGN.md](Documentation/DESIGN.md).

The core models are currency types: public value types intended to be
stored, passed, and composed throughout network infrastructure software.
For how these types represent IP value forms and where domain packages add
operational context, see [Relationship to CIPS](Documentation/DESIGN.md#relationship-to-cips)
and the [Contextual IP Prefix Semantics Internet-Draft](https://datatracker.ietf.org/doc/draft-munro-cips/).

**Swift for Network Infrastructure.** `swift-cidr` is a foundation for Swift
applications that model, validate, configure, and operate on IP networks. Built
from the network model outward, it provides type-safe foundations for IP
infrastructure software: routing, addressing, policy, validation,
configuration, and control-plane data.

`swift-cidr` brings native CIDR currency types to Swift on Server, apps,
services, tooling, and network control-plane systems. It is not "Swift
networking" in the URLSession or socket-adapter sense, and it is not just
another IP address parser: it is a typed, pure Swift foundation for carrying
addresses, prefixes, networks, and endpoint values through network
infrastructure software without falling back to loosely typed strings or
POSIX-shaped state.

That scope includes routing protocols, RPKI validation, access-list builders,
IPAM systems, NETCONF/SSH configuration tooling, ping and diagnostic utilities,
and other systems that process high-volume IP data or control-plane state.

## Why CIDR

- Family-safe APIs expose familiar IPv4 and IPv6 names like `IPv4Address`,
  `IPv6Address`, `IPv4Network`, and `IPv6Network`, while keeping
  address-family boundaries explicit in the type system.
- `AddressFamily` models selected IANA address-family values as compile-time
  traits instead of runtime tags, carrying storage width, parser, formatter, and
  IANA family metadata in the type system.
- `AutonomousSystemNumber`, also available as `ASN`, is the canonical numeric
  AS-number value, while `AF.ASN` remains its IANA address-family marker.
- `IPNetwork` is first-class, so CIDR prefixes can participate directly in
  containment checks, subnet traversal, summarization, and mixed-family API
  boundaries. In this package, `CIDRForm` is a **protocol** shared by several forms—
  not a single hybrid `struct CIDR` wrapper around a host address (see
  [DESIGN.md](Documentation/DESIGN.md)).
- `IPAddressRange` represents one exact inclusive address interval independently
  of CIDR prefix structure, while `IPAddressCoverage` normalizes an exact union
  of ranges for deterministic containment and summarization.
- RPSL-style prefix-range operators model route-policy prefix selection with
  `^+`, `^-`, `^n`, and `^n-m` forms.
- Multicast group addresses and group-address ranges are modeled explicitly, so
  multicast CIDR notation does not inherit unicast subnet, host, or broadcast
  semantics.
- The core `CIDR` module stays pure Swift and dependency-free. POSIX and
  SwiftNIO support live at adapter boundaries instead of shaping the core type
  system.
- `IPv4Address` and `IPv6Address` expose fixed-size, network-byte-order
  `InlineArray` projections on supported toolchains and platforms while keeping
  integer storage as the canonical representation for CIDR math.
- The API is designed for network infrastructure software: routing, addressing,
  policy, validation, configuration, and control-plane data pipelines that need
  small value types, explicit family metadata, predictable formatting/parsing,
  and optional `CIDRNIO` interoperability for SwiftNIO users.
- Performance work is measured with benchmark coverage against Swift public APIs
  and system baselines, including IPv4/IPv6 `inet_pton` parser baselines and
  IPv4/IPv6 `inet_ntop` formatter baselines.

The package is organized around a family-bound core:

- `AddressFamily` is the compile-time trait that binds storage width, parsing,
   formatting, and IANA family metadata to selected registry families.
   `IPAddressFamily` narrows that surface to IP address families, with `AF.V4`
   and `AF.V6` as the concrete IPv4 and IPv6 marker types.
- `IPAddress<Family>` stores an IP address together with its prefix context.
- `IPNetwork<Family>` stores a canonical network boundary.
- `IPAddressRange<Family>` stores one inclusive address interval using strict
   `lower...upper` text, and `IPAddressCoverage<Family>` stores a normalized exact
   union of those intervals.
- `PrefixLength<Family>` validates CIDR prefix lengths per family.
- `IPMulticastGroup<Family>` and `IPMulticastGroupRange<Family>` model multicast
   destination identifiers and group-address ranges, with aliases such as
   `IPv4MulticastGroup` and `IPv6MulticastGroup`.
- `AnyIPAddress`, `AnyIPNetwork`, `AnyIPAddressRange`, and `AnyPrefixLength`
   provide mixed-family wrappers for boundary APIs.
- `AutonomousSystemNumber` stores a four-octet AS number and parses its canonical
  bare `asplain` decimal representation.
- `Port` stores numeric transport-layer port values and round-trips their
  canonical decimal text, while `IPEndpoint` combines an IP address with a
  port. Design intent treats endpoint, port, and future
   scoped IPv6 (`addr%zone`) as a **host/context layer** above pure prefix math
   (see [DESIGN.md](Documentation/DESIGN.md) and
   [issue #10](https://github.com/RouteObjects/swift-cidr/issues/10)).

## Standards Grounding

`swift-cidr` is built around established Internet standards and registry
terminology rather than package-specific interpretations.

**Type ↔ standards map, form comparison, and layering:**
[Documentation/DESIGN.md](Documentation/DESIGN.md).

**Dogfooding / usage examples:**
[Documentation/Examples.md](Documentation/Examples.md).

**Internals for contributors and prior-art explorers:**
[Documentation/INTERNALS.md](Documentation/INTERNALS.md).

Flagship references (full map in DESIGN.md):

- The [IANA Address Family Numbers registry](https://www.iana.org/assignments/address-family-numbers/address-family-numbers.xhtml)
  grounds `AddressFamily.ianaValue` and the selected registry families modeled by
  `AF`, including IPv4, IPv6, AS Number, 48-bit MAC, and 64-bit MAC.
- [RFC 791](https://datatracker.ietf.org/doc/html/rfc791) grounds IPv4 as a
  32-bit Internet address family.
- [RFC 4291](https://datatracker.ietf.org/doc/html/rfc4291) grounds IPv6 as a
  128-bit address family and defines conventional IPv6 text forms.
- [RFC 4632](https://datatracker.ietf.org/doc/html/rfc4632) is *Classless
  Inter-domain Routing: The Internet Address Assignment and Aggregation Plan*—not
  merely slash-text parsing. The package’s abbreviated Classless / Inter-domain /
  Routing reading is in
  [DESIGN.md §2](Documentation/DESIGN.md#2-narrative-rfc-4632-and-expanded-prefix-usage).
- [RFC 7020](https://datatracker.ietf.org/doc/html/rfc7020) describes the
  Internet Numbers Registry System for globally unique IP address space and AS
  numbers; that registry and delegation context is why `CIDRBlock` exists as a
  neutral address-space block separate from host addresses and configured
  network prefixes.
- [RFC 5952](https://datatracker.ietf.org/doc/html/rfc5952) guides compressed
  IPv6 text formatting.
- [RFC 2622](https://datatracker.ietf.org/doc/html/rfc2622#section-2) defines
  the RPSL address-prefix-range operators modeled by `NetworkPrefixRange`.
- [RFC 6308](https://datatracker.ietf.org/doc/html/rfc6308) informs the
  multicast address allocation and assignment model used by multicast types.
- [RFC 1930](https://datatracker.ietf.org/doc/html/rfc1930) defines the
  Autonomous System concept modeled by `AutonomousSystemNumber` and identified
  by the `AF.ASN` family marker. ASNs appear with BGP, RPKI ROAs, IRR, and
  policy—not only BGP.
- [RFC 5396](https://datatracker.ietf.org/doc/html/rfc5396) defines bare decimal
  `asplain` as the canonical textual representation of an AS number.
- [RFC 6793](https://datatracker.ietf.org/doc/html/rfc6793) defines four-octet
  AS numbers, matching `AutonomousSystemNumber`'s `AF.ASN.Storage` backing.

## Learning Guides

The package includes short learning guides for developers who know Swift but may
not have deep network-architecture background:

- [CIDR Foundations](Documentation/Learning/01-cidr-foundations.md)
- [Subnets, Supernets, and Aggregation](Documentation/Learning/02-subnet-supernet-aggregation.md)
- [CIDR Context Use Cases](Documentation/Learning/03-cidr-context-use-cases.md)

These guides explain why `swift-cidr` separates host addresses, network
prefixes, Regional Internet Registry-style delegated CIDR blocks, and multicast
group ranges into distinct types while leaving operational context to higher
layers. For a single map of types to standards and the math vs host/context
split, start with [DESIGN.md](Documentation/DESIGN.md).

## Modules

- `CIDR`: Core address, network, prefix, mixed-family, and endpoint types.
- `CIDRArgumentParser`: Opt-in Swift Argument Parser conformances for `Port`,
  `AutonomousSystemNumber`, family-bound address, endpoint, network, and
  prefix-length values, plus the `AnyIPAddress` and `AnyIPNetwork`
  mixed-family boundary types. See
  [CIDRArgumentParser.md](Documentation/CIDRArgumentParser.md).
- `CIDRPOSIX`: POSIX interoperability helpers for address families and
  `sockaddr` conversion.
- `CIDRNIO`: SwiftNIO adapters for `ByteBuffer` and `SocketAddress`. Importing
  `CIDRNIO` is explicit, and the core `CIDR` target does not import `NIOCore`.

IANA registry datasets are intentionally outside the core `CIDR` package,
keeping this package focused on value types, parsing, formatting, and CIDR math.

### Swift Argument Parser Integration

Beginning with `swift-cidr` 0.7.0, CLI targets can opt into direct
`@Option` / `@Argument` parsing by depending on `CIDR`, `CIDRArgumentParser`,
and Swift Argument Parser, then importing all three modules explicitly:

```swift
import ArgumentParser
import CIDR
import CIDRArgumentParser

struct PeerOptions: ParsableArguments {
    @Option var peer: IPv4Address
    @Option var port: Port = Port(179)
    @Option(name: .customLong("local-as"))
    var localAS: AutonomousSystemNumber = AutonomousSystemNumber(65001)
    @Option(name: .customLong("local-address"))
    var localAddress: IPv4Address?
    @Option(name: .customLong("allowed-prefix"))
    var allowedPrefix: IPv4Network?
    @Option(name: .customLong("listen-endpoint"))
    var listenEndpoint: IPEndpoint<V6>?
    @Option(name: .customLong("maximum-prefix-length"))
    var maximumPrefixLength: IPv4PrefixLength?
    @Option(name: .customLong("next-hop"))
    var nextHop: AnyIPAddress?
    @Option(name: .customLong("route"))
    var route: AnyIPNetwork?
}
```

The adapter accepts numeric ports, bare asplain ASNs, and literal IPv4 or IPv6
addresses. Bare addresses receive `/32` or `/128` context, and an explicit valid
prefix is preserved. It also parses family-bound endpoints, networks, and
standalone prefix lengths: endpoints require a numeric port (and brackets around
IPv6), networks require an explicit prefix and clear host bits to the canonical
network boundary, and prefix lengths must fit their address family.
`AnyIPAddress` and `AnyIPNetwork` provide the same address and network behavior
when the family is selected from each literal at runtime, which is useful for
dual-stack CLI boundaries. DNS names, service-name ports, `AS`-prefixed/asdot
ASNs, and an explicit empty option value are rejected. Omit an optional option
to get `nil`.

The `CIDR`, `CIDRPOSIX`, and `CIDRNIO` targets do not depend on or link Swift
Argument Parser. SwiftPM does resolve `swift-argument-parser` as part of the
overall `swift-cidr` package graph because it is declared in the package
manifest; only targets that opt into `CIDRArgumentParser` link the adapter and
Argument Parser. No modules are underscored re-exports.

## Toolchains and Platforms

- Swift 6.2 or later
- Swift 6.2 or later Command Line Tools for command-line and editor-based
  workflows
- Minimum Apple deployment targets:
  - macOS 15
  - iOS 18

The Apple platform minimums come from this toolchain's built-in `UInt128`
availability. The `InlineArray` and `Span` octet adapters require macOS 26, iOS 26,
tvOS 26, watchOS 26, or visionOS 26; existing APIs retain the package's lower
deployment targets. Linux validation is handled in CI, including the Swift 6.2
minimum toolchain.

On macOS with standalone Command Line Tools, use the repository test wrapper:

```bash
./scripts/test.sh
```

The wrapper still runs SwiftPM tests. It only adds the Swift Testing framework
and runtime paths needed by standalone Command Line Tools installations where
plain `swift test` cannot locate `Testing.framework`.

For local Linux validation with Docker Desktop, use the Linux wrapper:

```bash
./scripts/linux-test.sh
```

The wrapper uses the official `swift:6.3` image and defaults to `linux/amd64` to
match GitHub Actions. On Apple Silicon, a faster architecture-native smoke test
is available with:

```bash
CIDR_LINUX_PLATFORM=linux/arm64 ./scripts/linux-test.sh
```

Use the interactive Linux shell when diagnosing platform-specific failures:

```bash
./scripts/linux-test.sh shell
```

## Examples

### Parse and Format

```swift
import CIDR

if let host = IPv4Address("192.0.2.1/24"),
   let port = Port("53") {
    let endpoint = IPEndpoint(address: host, port: port)

    print(host.description)
    // 192.0.2.1/24

    print(port.description)
    // 53

    print(host.network.description)
    // 192.0.2.0/24

    print(endpoint.description)
    // 192.0.2.1/24:53
}
```

### Network-Order Octets

On Swift 6.2 or later, `IPv4Address` and `IPv6Address` can exchange address bits
with packet, protocol, and FFI boundaries through fixed-size `InlineArray`
values and construct addresses from borrowed `Span<UInt8>` values. On Apple
platforms these APIs require macOS 26, iOS 26, tvOS 26,
watchOS 26, or visionOS 26.

```swift
import CIDR

let wireOctets: InlineArray<4, UInt8> = [192, 0, 2, 129]

let address = IPv4Address(octets: wireOctets)

print(address.description)
// 192.0.2.129/32

let projected = address.octets
print(projected[0], projected[1], projected[2], projected[3])
// 192 0 2 129
```

Octets use network byte order, with the most-significant octet first. They are
an owned projection of address bits only: they do not carry prefix length,
network canonicalization, or IPv6 scope. The integer-backed address remains the
math representation. This adapter is an exact, allocation-free, text-free
interoperability boundary; it does not replace integer storage or model a
borrowed `View`.

The failable Span constructors accept exactly four bytes for IPv4 or sixteen
bytes for IPv6. Empty, shorter, and longer spans return `nil`. Slices may start
at any byte offset; no integer alignment is required. The bytes are copied into
an owned address value without allocating, and the address retains no borrowed
storage. Both constructor forms preserve every address bit and the supplied
prefix context; omitted prefixes default to `/32` or `/128`.

```swift
let packet: InlineArray<6, UInt8> = [0xAA, 192, 0, 2, 129, 0xBB]
let addressBytes = packet.span.extracting(1..<5)

if let prefix = IPv4PrefixLength(24),
   let address = IPv4Address(octets: addressBytes, prefixLength: prefix) {
    print(address.description)
    // 192.0.2.129/24 — host bits are preserved
}

let invalid = IPv4Address(octets: packet.span)
// nil: the complete packet has six bytes, not four

let ipv6Bytes: InlineArray<16, UInt8> = [
    0x20, 0x01, 0x0D, 0xB8, 0, 0, 0, 0,
    0, 0, 0, 0, 0, 0, 0, 1,
]
if let address = IPv6Address(octets: ipv6Bytes.span) {
    print(address.description)
    // 2001:db8::1/128
}
```

The Span constructors validate the length before reading. With a Swift 6.4 or
newer compiler, they use safe `RawSpan.load` and explicitly convert from network
byte order. Swift 6.2 and 6.3 compilers reuse the fixed-size octet constructors
through safe indexed reads. The `#if compiler(>=6.4)` selection preserves the
package's Swift 6.2 minimum and the same OS 26 availability. Both paths perform
allocation-free, fixed-size copying, not zero-copy conversion.

Four locked currency benchmarks cover IPv4 and IPv6 octet projection and
reconstruction. Their configured p50, p75, and p90 gates require zero mallocs,
object allocations, retains, and releases; see the
[benchmark methodology](Benchmarks/README.md).

This standard-library octet boundary coexists with the richer `CIDRPOSIX` and
`CIDRNIO` adapters. On Linux and Apple OS 26 or later, the `CIDRNIO`
`SocketAddress` bridge consumes this same octet projection when copying address
bytes to and from POSIX socket fields. Supported pre-26 Apple deployments retain
a private, behavior-equivalent integer network-byte-order fallback because
`InlineArray` is not back-deployed. The `ByteBuffer` bridge remains integer
network-byte-order I/O.

The `InlineArray` used by `CIDRNIO` is a transient, owned transfer value. It is
not the literal storage of `SocketAddress`, a zero-copy representation, or a
borrowed `View`. The allocation-free evidence above applies to the octet
projection itself; it is not a claim that constructing a SwiftNIO
`SocketAddress` performs no allocations. Integer-backed address identity and
CIDR math remain canonical in every case.

A future opt-in `CIDRNetworkingTypes` module could use this octet boundary to
bridge with `swift-networking-types`. The
[bridge proposal](Documentation/Proposals/CIDRNetworkingTypes.md) records the
six conversion shapes, explicit prefix-context loss, and the upstream Swift 6.4
requirement. That module is not implemented or included as a package dependency.

### Subnet Math

```swift
import CIDR

if let network = IPv4Network("192.0.2.0/24"),
   let start = IPv4Address("192.0.2.0"),
   let end = IPv4Address("192.0.2.255") {
    let subnets = Array(network.subnets(prefixLength: 26)).map(\.description)
    let summary = IPv4Network.summarize(from: start, to: end).map(\.description)

    print(subnets)
    // ["192.0.2.0/26", "192.0.2.64/26", "192.0.2.128/26", "192.0.2.192/26"]

    print(summary)
    // ["192.0.2.0/24"]
}
```

The `summarize(from:to:into:)` overload appends to a caller-owned array:

```swift
var networks: [IPv4Network] = []
IPv4Network.summarize(
    from: IPv4Address(address: 0xC0000201),
    to: IPv4Address(address: 0xC00002FE),
    into: &networks
)
```

`IPAddressRange` and `IPAddressCoverage` also provide
`summarizedNetworks(into:)`. Each call preserves earlier elements and appends
its own ordered, minimal summary; it does not merge or reorder the existing
destination. Reversed endpoints and empty coverage append nothing. Coverage
appends avoid per-range temporary arrays. Retaining capacity can also reuse
destination storage, although growth or copy-on-write can still allocate.

### Contextual Address Traversal and Containment

`IPNetwork` and its explicit `addresses` view yield addresses with the parent
network's prefix context. Named containment checks the whole candidate context;
sequence membership checks equality with a yielded element:

```swift
import CIDR

if let network = IPv4Network("192.0.2.0/30"),
   let contextual = IPv4Address("192.0.2.1/30"),
   let host = IPv4Address("192.0.2.1/32"),
   let subnet = IPv4Network("192.0.2.2/31") {
    print(Array(network.addresses).map(\.description))
    // ["192.0.2.0/30", "192.0.2.1/30", "192.0.2.2/30", "192.0.2.3/30"]

    print(network.contains(address: host))           // true
    print(network.contains(subnet: subnet))          // true
    print(network.addresses.contains(contextual))    // true
    print(network.addresses.contains(host))          // false
}
```

Named containment and exact sequence membership run in O(1). Enumeration still
visits every address; use `network.addresses.prefix(10)` for a bounded sample.
The legacy unlabeled network containment overloads are deprecated but retain
their previous behavior. See the [0.8.0 migration notes](Documentation/ReleaseNotes/0.8.0.md)
for address identity, endpoint changes, generic dispatch, socket boundaries,
and the unified prefix-length grammar. The
[0.9.0 migration notes](Documentation/ReleaseNotes/0.9.0.md) cover the `CIDRForm`
rename, family-number and storage-width changes, and concrete iterators.

### Address Parsing Policy

Every textual prefix length is unpadded unsigned ASCII decimal: `0`, `24`, and
`128` are valid when in range; `00`, `+24`, and `-0` are rejected. Existing
address initializers interpret padded IPv4 octets as decimal for compatibility.
Use an explicit policy when unpadded IPv4 literals are required:

```swift
let compatible = IPv4Address("012.0.0.1") // 12.0.0.1/32
let rejected = IPv4Address("012.0.0.1", policy: .strict) // nil
let contextual = IPv4Address("192.0.2.1/24", policy: .strict)
```

Strict parsing also rejects padded IPv4 octets inside IPv6 dotted notation.
It does not require IPv6 text to use one canonical spelling. After validating
an address, pass the typed value to transport adapters or use its
`addressLiteral` when text is necessary. Passing the original input to a system
resolver can reinterpret compatible padded IPv4 text as octal on some systems.

### Mixed-Family Boundary APIs

```swift
import CIDR

if let v4 = AnyIPAddress("192.0.2.1/24"),
   let v6 = AnyIPAddress("2001:db8::1/64") {
    let addresses = [v4, v6]

    for address in addresses {
        print(address.familyName, address.network.description)
    }
}
```

### Exact Address Coverage

`IPAddressRange` text is a strict, library-defined `lower...upper` form. It
models inclusive address coverage rather than preserving the CIDR prefixes that
may have produced that coverage. Adjacent and overlapping ranges can be
normalized into an `IPAddressCoverage`, whose containment lookup uses its
sorted range index.

```swift
import CIDR

if let lower = IPv4AddressRange("192.0.2.0...192.0.2.63"),
   let upper = IPv4AddressRange("192.0.2.64...192.0.2.127") {
    let coverage = IPAddressCoverage([upper, lower])

    print(coverage.ranges.map(\.description))
    // ["192.0.2.0...192.0.2.127"]

    print(coverage.summarizedNetworks().map(\.description))
    // ["192.0.2.0/25"]
}
```

`summarizedNetworks()` preserves the exact address union, but it does not retain
the original prefix lengths used to construct a range or coverage set.

### Autonomous System Numbers

```swift
import CIDR

if let asn = AutonomousSystemNumber("64496") {
    print(asn.rawValue)
    // 64496

    print(asn.description)
    // 64496
}
```

The numeric value intentionally does not accept the RPSL form `AS64496` or
legacy `asdot` text. Those lexical and policy concerns belong in higher-level
packages.

## Development

Common local commands:

```bash
swift build --target CIDR
swift build --target CIDRArgumentParser
swift build --target CIDRPOSIX
swift build --target CIDRNIO
./scripts/test.sh
./scripts/linux-test.sh
./scripts/benchmarks.sh build
./scripts/benchmarks.sh check
```

## Benchmarking

### TL;DR

Build, test, and run the primary public/API-facing benchmarks from the repository
root:

```bash
./scripts/test.sh
./scripts/benchmarks.sh run --no-progress --scale --time-units nanoseconds
./scripts/benchmarks.sh check
```

`./scripts/benchmarks.sh run` defaults to `CIDRBenchmarkTarget`, which exercises
the normal public APIs such as `IPv4Address`, `IPv6Address`, `IPNetwork`, and
formatting paths. Deeper benchmark targets for parser experiments, fixed-loop CPU
research, and SwiftNIO adapters are documented below.

### Benchmark Details

Benchmark tooling lives in the separate `Benchmarks/` package rather than the
root library package, so contributors may not see it when opening only the root
`Package.swift` in Xcode.

From the repository root:

```bash
./scripts/benchmarks.sh build
./scripts/benchmarks.sh run
./scripts/benchmarks.sh check
./scripts/benchmarks.sh update
./scripts/benchmarks.sh graph
```

The wrapper defaults to `CIDRBenchmarkTarget`, the public/API-facing benchmark
target.

For fixed-loop research benchmarks that report only user CPU time, select
`CIDRCPUBenchmarkTarget`:

```bash
CIDR_BENCHMARK_TARGET=CIDRCPUBenchmarkTarget ./scripts/benchmarks.sh run
```

For opt-in SwiftNIO adapter benchmarks, select `CIDRNIOBenchmarkTarget`:

```bash
CIDR_BENCHMARK_TARGET=CIDRNIOBenchmarkTarget ./scripts/benchmarks.sh run
```

Open `Benchmarks/Package.swift` separately in Xcode if you want the benchmark
package to appear in Xcode's package navigator.

Benchmark details live in [Benchmarks/README.md](Benchmarks/README.md), and the
root wrapper script lives at [scripts/benchmarks.sh](scripts/benchmarks.sh).
Benchmark tooling is intentionally isolated in the nested `Benchmarks` package
so normal library builds, tests, and non-macOS Apple destinations do not pull
in Benchmark.
Linux remains part of normal build/test CI, and the opt-in Linux benchmark job
checks benchmark target compilation. Benchmark-threshold validation remains a
local/macOS workflow unless it is explicitly run on Linux.

## License

`CIDR` is licensed under Apache-2.0. See [LICENSE](LICENSE).
