Title: Mail::MIMEDefang::Antivirus::Legacy::Kaspersky(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::Kaspersky is the legacy Kaspersky (AvpLinux, aveclient, kavscanner) scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::Kaspersky
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::Kaspersky - Kaspersky support (AvpLinux, aveclient and kavscanner)

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

The interfaces handled here (AvpLinux, aveclient, kavscanner) belong to earlier Kaspersky Linux products.  The current Kaspersky Endpoint Security for Linux is driven through kesl-control, which is not supported.
