Title: Mail::MIMEDefang::Antivirus::Legacy::FProt(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::FProt is the legacy F-Prot (f-prot, fpscan, fprotd) scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::FProt
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::FProt - F-Prot support (f-prot, fpscan, fprotd and fprotd v6)

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

F-Prot reached end of life on 2021-07-31 and no longer receives signature updates.
