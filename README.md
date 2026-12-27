# beef-generator

[![CI](https://github.com/lightwebinc/beef-generator/actions/workflows/ci.yml/badge.svg)](https://github.com/lightwebinc/beef-generator/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/lightwebinc/beef-generator)](https://github.com/lightwebinc/beef-generator/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/lightwebinc/beef-generator.svg)](https://pkg.go.dev/github.com/lightwebinc/beef-generator)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

> Part of the [**BSV Layered Multicast**](https://github.com/lightwebinc/bsv-multicast) open-source project; see the main repository for the full architecture, design docs, and BRC specifications.

Traffic generator for the BRC-148 BEEF object plane: `beef-gen` submits BEEF
submission records (topic list + BEEF object) to a shard-proxy ingress port:
the open tx port (8725) or the dedicated BEEF lane (8728).

![beef-gen builds a submission record from a topic list and an object and writes it to a shard-proxy ingress port; the object plane carries it to consumers.](docs/figures/beef-gen.svg)

It is the **reference producer** for the
[BRC-149](https://github.com/bsv-blockchain/BRCs/blob/master/transactions/0149.md)
submission-record format on the
[BRC-148](https://github.com/bsv-blockchain/BRCs/blob/master/transactions/0148.md)
BEEF object plane. The wire codecs live in
[shard-common](https://github.com/lightwebinc/shard-common) `objfmt`; this repo
exercises them end to end.

Objects are synthetic (valid BEEF-family leading marker + seeded bytes; the
fabric never parses past the marker) or the real BRC-62 specification example
(`-encoding real`) for verbatim-carriage proofs. Every record is self-verified
before writing, and every synthetic emission carries a unique ContentID so
ingress dedup never suppresses generator traffic.

```sh
go build ./cmd/beef-gen
./beef-gen -addr '[::1]:8725' -topics tm_demo -count 100
```

See [docs/architecture.md](docs/architecture.md) and
[docs/configuration.md](docs/configuration.md). Canonical specs:
[BRC-148](https://github.com/bsv-blockchain/BRCs/blob/master/transactions/0148.md)
and [BRC-149](https://github.com/bsv-blockchain/BRCs/blob/master/transactions/0149.md);
detailed design and rationale in the
[bsv-multicast docs](https://github.com/lightwebinc/bsv-multicast/blob/main/docs/brc-148-shard-domain-beef-plane.md).

## Requirements

- Go 1.26.2 or later
- A reachable shard-proxy TCP ingress port: the tx port over TCP (the proxy's
  `-tcp-listen-port`, off by default) or the BEEF lane (`-beef-listen-port`)

## Releases

Releases and release notes live on [GitHub Releases](https://github.com/lightwebinc/beef-generator/releases); there is no CHANGELOG.

## License

Apache 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
Third-party notices are in [NOTICE](NOTICE) and [LICENSE-THIRD-PARTY](LICENSE-THIRD-PARTY).
