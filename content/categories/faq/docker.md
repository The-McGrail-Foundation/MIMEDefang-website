Title: Is there a Docker image available for MIMEDefang?
Date: 2026-06-27 00:00:00
Category: faq
Description: Official MIMEDefang Docker images on Docker Hub: mimedefang/postfix and mimedefang/sendmail, plus the mimedefang/laya and mimedefang/gliclass ML model servers.
Num: 021
Audience: admin
Status: published

Yes. The MIMEDefang project publishes official Docker images on
[Docker Hub](https://hub.docker.com/u/mimedefang), one per supported MTA.
Use them rather than building your own: they are rebuilt for every release.

- [mimedefang/postfix](https://hub.docker.com/r/mimedefang/postfix) - MIMEDefang with Postfix
- [mimedefang/sendmail](https://hub.docker.com/r/mimedefang/sendmail) - MIMEDefang with Sendmail

Pull the latest release, or pin a version:

    docker pull mimedefang/postfix
    docker pull mimedefang/sendmail:v3.8.0

| Tag | Purpose |
|-----|---------|
| `latest` | Current stable release, production image (no build tools) |
| `vX.Y.Z` | Pinned release, e.g. `v3.8.0` |
| `ci` | Full build toolchain, used by the MIMEDefang test suite |

Mount your filter on `/etc/mail/mimedefang-filter`; see the
[Getting Started guide](/getting-started/#with-docker) for a complete `docker run`
example and the image pages on Docker Hub for every environment variable and
volume.

The model servers used by the machine-learning classifier
([Mail::MIMEDefang::ML](/man_Mail::MIMEDefang::ML.html), MIMEDefang 3.8+) are
official images too, with `-preload` (model included), `-cuda` and `-multilang`
variants:

- [mimedefang/laya](https://hub.docker.com/r/mimedefang/laya)
- [mimedefang/gliclass](https://hub.docker.com/r/mimedefang/gliclass)

The Dockerfiles and Compose files are in the
[MIMEDefang-Docker](https://github.com/The-McGrail-Foundation/MIMEDefang-Docker)
repository.

OpenSMTPD is also a supported MTA, but no Docker image is published for it
yet.
