Title: Mail::MIMEDefang::Antivirus::Legacy::FSAV(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::FSAV is the legacy F-Secure Anti-Virus (fsav) scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::FSAV
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::FSAV - F-Secure Anti-Virus (fsav) support

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

F-Secure Linux Security 11 reached end of support on 2020-12-31.  Its successor does not provide the fsav command.
