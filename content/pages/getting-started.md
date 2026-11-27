Title: Getting Started with MIMEDefang
Description: Install MIMEDefang, write your first Perl milter filter, and connect to Sendmail, Postfix or OpenSMTPD. Complete step-by-step getting-started guide.
Author: gbechis
Slug: getting-started/index
Status: published
Template: documentation

# Getting Started with MIMEDefang

MIMEDefang is a mail filtering framework that hooks into Sendmail or Postfix via the Milter API, and into OpenSMTPD via a native filter. You write your filtering logic in Perl; MIMEDefang handles the integration with the MTA.

Migrating from amavisd-new, or already running rspamd? See [MIMEDefang vs rspamd and amavisd-new](/comparison/).

---

## Prerequisites

- **MTA** – Sendmail 8.12+ with milter support, Postfix 2.3+ with milter support enabled, or OpenSMTPD with the [OpenSMTPD filter](/download/).
- **Perl** – Perl 5.10 or later with the `MIME::Tools` distribution installed.
- **Root access** – required for installation and service management.

---

## Installation

<a id="with-docker"></a>

### With Docker (quickest)

The MIMEDefang project publishes official images on [Docker Hub](https://hub.docker.com/u/mimedefang),
ready to run with the MTA already configured:

- [mimedefang/postfix](https://hub.docker.com/r/mimedefang/postfix) - MIMEDefang with Postfix
- [mimedefang/sendmail](https://hub.docker.com/r/mimedefang/sendmail) - MIMEDefang with Sendmail

Use the official images rather than building your own: they are rebuilt for every release
and tagged `latest` and with the release version (e.g. `v3.8.0`).

```
docker pull mimedefang/postfix:v3.8.0

docker run -d --name mimedefang \
    -e MAIL_DOMAIN=example.com \
    -e MAIL_HOST=mail.example.com \
    -v /path/to/mimedefang-filter:/etc/mail/mimedefang-filter:ro \
    -v mimedefang-spool:/var/spool/MIMEDefang \
    -v mimedefang-quarantine:/var/spool/MD-Quarantine \
    -p 25:25 \
    mimedefang/postfix:v3.8.0
```

Without a mounted filter the container starts with a built-in pass-through filter. The Docker Hub pages
list every environment variable and volume; ready-made Compose files for production and CI are in the
[MIMEDefang-Docker](https://github.com/The-McGrail-Foundation/MIMEDefang-Docker) repository
(`docker-compose-postfix.yml`, `docker-compose-sendmail.yml`).

The model servers used by the [machine-learning classifier](/man_Mail::MIMEDefang::ML.html) are also
available as official images: [mimedefang/laya](https://hub.docker.com/r/mimedefang/laya) and
[mimedefang/gliclass](https://hub.docker.com/r/mimedefang/gliclass).

### From a package manager

On Fedora / RHEL / CentOS:

```
dnf install mimedefang
```

On Debian / Ubuntu:

```
apt-get install mimedefang
```

### From source

```
./configure
make
make install
```

The default installation places binaries in `/usr/bin/` and looks for the filter script at `/etc/mail/mimedefang-filter`.

---

## Your First Filter

MIMEDefang reads its filtering logic from a Perl file called `mimedefang-filter`. A minimal filter that accepts every message looks like this:

```perl
sub filter_end {
    return action_accept();
}

1;
```

Save this as `/etc/mail/mimedefang-filter`. You can test it before starting the daemon:

```
mimedefang.pl -f /etc/mail/mimedefang-filter /path/to/test/dir
```

This runs your filter offline against a message directory and reports any errors.

For a complete filter with spam and virus checks, attachment blocking, SPF and DKIM, use the [Filter Generator](/filter-generator/).

---

## Starting the Service

MIMEDefang consists of two processes. The multiplexor manages a pool of Perl workers; the main daemon communicates with the MTA.

### With systemd

```
systemctl enable --now mimedefang
```

### Manually

Start the multiplexor first, then the daemon:

```
mimedefang-multiplexor -s /var/run/mimedefang/mimedefang-multiplexor.sock \
    -f /etc/mail/mimedefang-filter

mimedefang -p inet:8998@localhost \
    -m /var/run/mimedefang/mimedefang-multiplexor.sock \
    -U defang
```

Consult the [mimedefang(8)](../man_mimedefang.html) and [mimedefang-multiplexor(8)](../man_mimedefang-multiplexor.html) man pages for the full list of options.

---

## Telling Your MTA to Use the Filter

### Sendmail

Add this line to your `sendmail.mc` and rebuild:

```
INPUT_MAIL_FILTER(`mimedefang', `S=inet:8998@localhost, F=T, T=S:360s;R:360s;E:15m')
```

### Postfix

Postfix communicates with MIMEDefang through the milter (mail filter) interface. You need Postfix 2.3 or later.

**1. Choose a socket type**

MIMEDefang can listen on either a TCP socket or a Unix socket.

TCP (simpler, works across hosts):

```
mimedefang -p inet:8998@127.0.0.1 \
    -m /var/run/mimedefang/mimedefang-multiplexor.sock \
    -U defang
```

Unix socket (lower overhead, same host only):

```
mimedefang -p local:/var/run/mimedefang/mimedefang.sock \
    -m /var/run/mimedefang/mimedefang-multiplexor.sock \
    -U defang
```

**2. Register the milter in `main.cf`**

For a TCP socket:

```
smtpd_milters = inet:127.0.0.1:8998
non_smtpd_milters = inet:127.0.0.1:8998
milter_default_action = accept
```

For a Unix socket:

```
smtpd_milters = unix:/var/run/mimedefang/mimedefang.sock
non_smtpd_milters = unix:/var/run/mimedefang/mimedefang.sock
milter_default_action = accept
```

- `smtpd_milters` applies the filter to mail received over SMTP.
- `non_smtpd_milters` applies it to locally submitted mail (e.g. from `sendmail` or `pickup`). Omit this line if you only want to filter inbound SMTP.
- `milter_default_action = accept` tells Postfix to accept mail if MIMEDefang is unavailable, avoiding a mail outage during restarts.

**3. Reload Postfix**

```
postfix reload
```

Postfix will now pass every incoming message through MIMEDefang before delivery.

### OpenSMTPD

OpenSMTPD does not use the `mimedefang` milter daemon: its filter, [filter-mimedefang.pl](../man_filter-mimedefang.pl.html),
talks directly to `mimedefang-multiplexor`. Install it from CPAN (`cpan Mail::MIMEDefang::OpenSMTPD`) or from the
[release tarball](/download/), then add to `/etc/mail/smtpd.conf`:

```
filter "mimedefang" proc-exec "filter-mimedefang.pl" user _mdefang group _mdefang
listen on all filter "mimedefang"
```

Add `-r`, `-H`, `-s` or `-t` to the `proc-exec` command to also run `filter_relay`, `filter_helo`,
`filter_sender` and `filter_recipient`. Check the configuration and reload:

```
smtpd -n && rcctl reload smtpd
```

See [How do I integrate MIMEDefang with OpenSMTPD?](/how-do-i-integrate-mimedefang-with-opensmtpd.html) for the
multiplexor socket, permissions and the MIMEDefang features that OpenSMTPD cannot support.

---

## Next Steps

- Build a complete filter with the [Filter Generator](/filter-generator/).
- Browse the [code snippets](/snippets/) for ready-to-use filter examples (spam checks, DKIM signing, greylisting, and more).
- Read the [mimedefang-filter(5)](../man_mimedefang-filter.html) man page for the complete filter callback reference.
- Explore the full [API documentation](/documentation/) for all available Perl modules.
- Ask questions on the [mailing list](/mailing-list/).
