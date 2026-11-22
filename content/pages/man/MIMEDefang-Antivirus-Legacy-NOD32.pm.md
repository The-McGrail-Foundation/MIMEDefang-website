Title: Mail::MIMEDefang::Antivirus::Legacy::NOD32(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::NOD32 is the legacy ESET NOD32 scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::NOD32
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::NOD32 - ESET NOD32 command-line scanner support

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

ESET still sells Linux server products (ESET Server Security for Linux), which have their own command-line scanner.  It might still be compatible with the supported command-line interface.
