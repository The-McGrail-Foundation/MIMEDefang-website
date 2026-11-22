Title: Mail::MIMEDefang::Antivirus::Legacy::CSAV(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::CSAV is the legacy Command Anti-Virus (csav) scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::CSAV
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::CSAV - Command Anti-Virus (csav) support

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

Command AntiVirus was acquired by Commtouch (later Cyren) in 2010, and no current standalone Linux product is now available.
