Title: Mail::MIMEDefang::Antivirus::Legacy::Sophos(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::Sophos is the legacy Sophos (sweep, savscan, Sophie) scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::Sophos
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::Sophos - Sophos support (sweep, savscan and the Sophie daemon)

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

Sophos Anti-Virus for Linux (savscan, formerly sweep) reached end of life on 2023-07-20 and no longer receives signature updates.
