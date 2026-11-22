Title: Mail::MIMEDefang::Antivirus::Legacy::NVCC(3) - man page
Description: Mail::MIMEDefang::Antivirus::Legacy::NVCC is the legacy Norman Virus Control (nvcc) scanner interface of Mail::MIMEDefang::Antivirus, kept for backward compatibility.
Author: gbechis
Slug: man_Mail::MIMEDefang::Antivirus::Legacy::NVCC
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Antivirus::Legacy::NVCC - Norman Virus Control (nvcc) support

# DESCRIPTION

This is a legacy scanner interface, kept for backward compatibility.
This module is loaded on demand by [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html),
the first time one of its scanners is initialized or used.  Filters should
keep calling these routines through [Mail::MIMEDefang::Antivirus](man_Mail::MIMEDefang::Antivirus.html), which
provides the original function names, instead of loading this module
directly.

# STATUS

Norman was acquired by AVG in 2014, and no current Norman Linux scanner is available.
