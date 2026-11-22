Title: Mail::MIMEDefang::Antivirus::Legacy::Trend(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::Trend is the legacy Trend Micro (Filescanner, Trophie) scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::Trend
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::Trend - Trend Micro support (Filescanner and the Trophie daemon)

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

Trend Micro still sells ServerProtect for Linux, which has its own command-line interface.  It might still be compatible with this interface. 
