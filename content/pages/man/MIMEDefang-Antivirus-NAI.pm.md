Title: Mail::MIMEDefang::Antivirus::NAI(3) - man page
Description: Mail::MIMEDefang::Antivirus::NAI implements the NAI/McAfee (now Trellix) uvscan scanner used by Mail::MIMEDefang::Antivirus.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::NAI
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::NAI - NAI/McAfee (now Trellix) uvscan support

# DESCRIPTION

This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

The McAfee (now Trellix) command-line scanner, uvscan, is still sold and lists Linux among its platforms.
