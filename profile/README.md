# Granite Storage

**Simple, durable, S3-compatible object storage for a single machine.**

Granite is an open source object storage server for people who want one binary, one machine and data that is still there after a crash. It is a ground-up, clean-room project under the Apache-2.0 license.

> **Status:** early design stage. There is no release yet. Nothing here is ready for production use.

## What we are building

- **Durable by design.** A successful write survives `kill -9` and power loss. We will publish the crash-test harness that checks this.
- **Simple to run.** One static binary, no cluster, no external database.
- **Recoverable.** Objects are stored as plain files with a documented on-disk format, so your data can be read without Granite.
- **S3-compatible.** Tested against the ceph/s3-tests suite, with a public compatibility table.

## Principles

- Apache-2.0, with no CLA and no relicensing.
- No paid edition and no feature-gated open source release.
- No telemetry.
- A clear, fixed scope: one machine, done well.

## Get involved

Repositories will appear here as the project takes shape. Watch this organization to follow along. See [CONTRIBUTING](CONTRIBUTING.md) for how we work and [SECURITY](SECURITY.md) for reporting vulnerabilities.
