Title: releases
Description: MIMEDefang's releases
Author: admin_f0tn7wrk
Slug: _releases
Status: hidden

## Latest Releases

<span class="badge bg-primary fs-6">MIMEDefang v3.8.1</span> <span class="text-muted small">released 2026-11-23</span>

MIMEDefang 3.8.1 is currently available for [download](/download/). It improves how build and test
dependencies are handled; 3.8.0 was a feature release: a
[machine-learning ham/spam/phishing classifier](/man_Mail::MIMEDefang::ML.html) with local Laya,
GLiClass or OpenAI-compatible backends, the [mimedefang-dashboard](/man_mimedefang-dashboard.html)
live web console, parallel virus and spam scans, and per-worker DNS caching. It also includes the
3.7.2 security fixes ([details](/security/)). See the [Changelog](/documentation/Changelog.html).

<span class="badge bg-primary fs-6">OpenSMTPD filter v1.1</span> <span class="text-muted small">released 2026-11-27</span>

The [OpenSMTPD filter](/man_filter-mimedefang.pl.html) 1.1 fixes the filter on OpenBSD when the multiplexor
socket is not in the default location (`-m`). 1.0 made the filter a CPAN distribution,
[Mail-MIMEDefang-OpenSMTPD](https://metacpan.org/dist/Mail-MIMEDefang-OpenSMTPD), with its helpers in the new
[Mail::MIMEDefang::OpenSMTPD](/man_Mail::MIMEDefang::OpenSMTPD.html) module. It adds a `-s` option to run
`filter_sender` checks, passes TLS details to the filter as Sendmail macros and comes with a regression test suite.
See [how to set it up](/how-do-i-integrate-mimedefang-with-opensmtpd.html), the [Changelog](/documentation/Changelog-OpenSMTPD.html) and the
[GitHub repository](https://github.com/The-McGrail-Foundation/MIMEDefang-smtpd-filter).

## Git Repository

<a href="https://github.com/The-McGrail-Foundation/MIMEDefang" class="btn btn-outline-dark btn-sm mb-2"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi" viewBox="0 0 16 16" aria-hidden="true"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8"/></svg> View on GitHub</a>
<a href="https://github.com/The-McGrail-Foundation/MIMEDefang/issues" class="btn btn-outline-dark btn-sm mb-2"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi" viewBox="0 0 16 16" aria-hidden="true"><path d="M4.355.522a.5.5 0 0 1 .623.333l.291.956A5 5 0 0 1 8 1c1.007 0 1.946.298 2.731.811l.29-.956a.5.5 0 1 1 .957.29l-.41 1.352A5 5 0 0 1 13 6h.5a.5.5 0 0 0 .5-.5V5a.5.5 0 0 1 1 0v.5A1.5 1.5 0 0 1 13.5 7H13v1h1.5a.5.5 0 0 1 0 1H13v1h.5a1.5 1.5 0 0 1 1.5 1.5v.5a.5.5 0 1 1-1 0v-.5a.5.5 0 0 0-.5-.5H13a5 5 0 0 1-10 0h-.5a.5.5 0 0 0-.5.5v.5a.5.5 0 1 1-1 0v-.5A1.5 1.5 0 0 1 2.5 10H3V9H1.5a.5.5 0 0 1 0-1H3V7h-.5A1.5 1.5 0 0 1 1 5.5V5a.5.5 0 0 1 1 0v.5a.5.5 0 0 0 .5.5H3c0-1.364.547-2.601 1.432-3.503l-.41-1.352a.5.5 0 0 1 .333-.623M4 7v4a4 4 0 0 0 3.5 3.97V7zm4.5 0v7.97A4 4 0 0 0 12 11V7zM12 6a4 4 0 0 0-1.334-2.982A3.98 3.98 0 0 0 8 2a3.98 3.98 0 0 0-2.667 1.018A4 4 0 0 0 4 6z"/></svg> GitHub Issues</a>

## CPAN

<a href="https://metacpan.org/dist/Mail-MIMEDefang" class="btn btn-outline-secondary btn-sm mb-2"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi" viewBox="0 0 16 16" aria-hidden="true"><path d="M8.186 1.113a.5.5 0 0 0-.372 0L1.846 3.5l2.404.961L10.404 2zm3.564 1.426L5.596 5 8 5.961 14.154 3.5zm3.25 1.7-6.5 2.6v7.922l6.5-2.6V4.24zM7.5 14.762V6.838L1 4.239v7.923zM7.443.184a1.5 1.5 0 0 1 1.114 0l7.129 2.852A.5.5 0 0 1 16 3.5v8.662a1 1 0 0 1-.629.928l-7.185 2.874a.5.5 0 0 1-.372 0L.63 13.09a1 1 0 0 1-.63-.928V3.5a.5.5 0 0 1 .314-.464z"/></svg> Mail::MIMEDefang on MetaCPAN</a>

## Docker

<a href="https://hub.docker.com/u/mimedefang" class="btn btn-outline-secondary btn-sm mb-2"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi" viewBox="0 0 24 18" aria-hidden="true"><path d="M13.5 3H12V0h1.5v3zm-3 0H9V0h1.5v3zm-3 0H6V0h1.5v3zm6 3h-1.5V3H13.5v3zm-3 0H9V3h1.5v3zm-3 0H6V3h1.5v3zm-3 0H3V3h1.5v3zm9 3h-1.5V6H16.5v3zm-3 0H10.5V6H13.5v3zm-3 0H7.5V6H10.5v3zm-3 0H4.5V6H7.5v3zm-3 0H1.5V6H4.5v3zM23.3 9.5a3.6 3.6 0 0 0-2.8-1.2 3.8 3.8 0 0 0-.3-2.2H18a5.2 5.2 0 0 1 .1 2.4 5.7 5.7 0 0 0-2 .3C14.9 7 13 6.1 10.2 6.4c-2.8.4-4 2-4.5 3.3a4.9 4.9 0 0 0-3.1 1.1A4.3 4.3 0 0 0 1 14c0 2.4 1.9 4 4.3 4h13.4c2.1 0 4.1-1.4 4.6-3.3a3.7 3.7 0 0 0 0-5.2z"/></svg> Official images on Docker Hub</a>
