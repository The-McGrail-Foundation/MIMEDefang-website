Title: OpenSMTPD filter Changelog
Description: New features and fixes of the MIMEDefang OpenSMTPD filter (filter-mimedefang.pl) versions.
Author: gbechis
Slug: documentation/Changelog-OpenSMTPD
Status: published
Template: documentation

# OpenSMTPD filter Changelog

New features and fixes of the MIMEDefang OpenSMTPD filter, [filter-mimedefang.pl](../man_filter-mimedefang.pl.html).

**MIMEDefang OpenSMTPD filter 1.1** 2026-11-27

   * Fix the filter on OpenBSD when the multiplexor socket is not
     in the default location (`-m`)

**MIMEDefang OpenSMTPD filter 1.0** 2026-11-27

   * Helper code moved into the new Perl module
     [Mail::MIMEDefang::OpenSMTPD](../man_Mail::MIMEDefang::OpenSMTPD.html)
   * Build switched to ExtUtils::MakeMaker, the distribution is
     available from CPAN as [Mail-MIMEDefang-OpenSMTPD](https://metacpan.org/dist/Mail-MIMEDefang-OpenSMTPD)
   * New `-s` option to run `filter_sender` checks
   * Pass all TLS macros to the filter
   * Improved `RESULTS` file handling
   * Regression test suite under `t/`, GitHub Actions CI

**MIMEDefang-smtpd-filter 0.2** 2023-04-25

   * Implement the `relayok` command
   * Code refactoring, no functional change

**MIMEDefang-smtpd-filter 0.1** 2023-01-16

   * First public release
   * OpenSMTPD filter talking to mimedefang-multiplexor(8)
   * Support for the C, D, M and T protocol commands
   * Support for header insertion (at the correct position) and
     `action_delete_header`
   * `mx_id` saved and used when needed
   * Temporary directory cleaned up on disconnect, unveil(2) support
   * Warnings for unsupported MIMEDefang features logged via syslog(3)
   * Works with current MIMEDefang releases
