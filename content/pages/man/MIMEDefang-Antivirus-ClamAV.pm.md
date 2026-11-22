Title: Mail::MIMEDefang::Antivirus::ClamAV(3) - man page
Description: Mail::MIMEDefang::Antivirus::ClamAV implements the ClamAV scanners (clamd, clamdscan and clamscan) used by Mail::MIMEDefang::Antivirus.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::ClamAV
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::ClamAV - ClamAV support (clamd, clamdscan and clamscan)

# DESCRIPTION

This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

Actively maintained.  As of October 2026 ClamAV 1.5 is the current release, and the 1.4 LTS series is supported until August 2027.
