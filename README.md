# ClearSign

ClearSign helps treasury teams inspect Safe transactions before signing. The open-source Rust engine recomputes the signing hash and reports the fields it can read, along with any blind spots.

[Website](https://clearsign-dev.github.io/clearsign.dev/) · [Source](https://github.com/clearsign-dev/clearsign) · [Downloads](https://github.com/clearsign-dev/clearsign/releases) · [Website source](https://github.com/clearsign-dev/clearsign.dev)

## Evaluate the reviewer

Start with a public transaction. Compare the full hash on an independent device and check the [supported formats](https://github.com/clearsign-dev/clearsign/blob/main/docs/10-what-is-supported.md). A matching hash alone cannot establish contract behaviour.

The reviewer needs no keys. The signing platform is experimental and has only been tested in emulation. Keep real keys and funds out of evaluation builds. Read the [verification record](https://github.com/clearsign-dev/clearsign/blob/main/docs/03-verification-status.md) before relying on any result.

## Contact

Use [GitHub issues](https://github.com/clearsign-dev/clearsign/issues) for questions and [private security reporting](https://github.com/clearsign-dev/clearsign/security/advisories/new) for vulnerabilities. Leave confidential records, keys and recovery phrases out of both.
