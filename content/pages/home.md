Title: Home
Description: MIMEDefang 3.8.1 - open-source email filtering via the Milter API for Sendmail and Postfix, and a native filter for OpenSMTPD. Inspect, modify, or reject mail with custom Perl policies.
Author: admin_f0tn7wrk
latest_version: 3.0
Download_url: https://mimedefang.org/download.html
Slug: home
save_as: index.html
url:
Status: published

# What is MIMEDefang?

MIMEDefang is a flexible, open-source email filtering framework that integrates with Sendmail and Postfix via the Milter API, and with OpenSMTPD via a native filter, letting you write your filtering policies in Perl.

- **Powerful** - inspect, modify, accept, or reject any part of an email message during the SMTP transaction
- **Scriptable** - express complex policies in Perl with full access to the MIME tree, headers, and envelope
- **Integrates** - works with SpamAssassin, ClamAV, rspamd, DKIM signing, SPF, DMARC, and more
- **Proven** - in production since 2000, deployed across thousands of sites; free software under the GNU GPL
- **Portable** - runs on Linux, FreeBSD, Solaris, and most UNIX-like systems

**New in 3.8:** a [machine-learning spam and phishing classifier](/man_Mail::MIMEDefang::ML.html), the [mimedefang-dashboard](/dashboard-live-mail-flow.html) live web console, and parallel virus and spam scans. See the [Changelog](/documentation/Changelog.html).

[![mimedefang-dashboard, the live web console of MIMEDefang 3.8]({static}/images/dashboard/overview.png)](/dashboard-live-mail-flow.html)

Coming from amavisd-new or rspamd? [See how MIMEDefang compares](/comparison/).

<a href="/getting-started/" class="btn btn-primary me-2">Get Started</a>
<a href="/download/" class="btn btn-outline-secondary me-2">Download</a>
<a href="/getting-started/#with-docker" class="btn btn-outline-secondary">Run it with Docker</a>
