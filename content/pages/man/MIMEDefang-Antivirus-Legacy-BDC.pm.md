Title: Mail::MIMEDefang::Antivirus::Legacy::BDC(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::BDC is the legacy Bitdefender bdc scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::BDC
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::BDC - Bitdefender bdc support

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

No current release was found.  The most recent BitDefender Antivirus Scanner for Unices build found dates from 2014.
