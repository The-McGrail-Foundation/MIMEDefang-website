Title: Mail::MIMEDefang::Net(3) - man page
Description: Mail::MIMEDefang::Net are a set of methods that can be called from mimedefang-filter(5) to call network related services.
Author: gbechis
Slug: man_Mail::MIMEDefang::Net
Status: published
Template: documentation

# NAME

Mail::MIMEDefang::Net - Network related methods for email filters

# DESCRIPTION

Mail::MIMEDefang::Net are a set of methods that can be called
from `mimedefang-filter` to call network related services.

# METHODS

- expand\_ipv6\_address

    Method that returns an IPv6 address with all zero fields explicitly expanded,
    any field shorter than 4 hex digits will be padded with zeros.

- reverse\_ip\_address\_for\_rbl

    Method that returns the ip address in the appropriately-reversed format used
    for RBL lookups.

- relay\_is\_blacklisted

    Method that returns the result of the lookup (eg 127.0.0.2).
    Parameters are the ip address of the relay host and the domain of the
    rbl server.

- email\_is\_blacklisted

    Method that returns the result of the lookup (eg 127.0.0.2).
    Parameters are an email address, the domain of the
    hashbl server, and the type of hashing (MD5 or SHA1).

- is\_public\_ip4\_address $ip\_addr

    Returns true if $ip\_addr is a publicly-routable IPv4 address, false otherwise

- is\_public\_ip6\_address $ip\_addr

    Returns true if $ip\_addr is a publicly-routable IPv6 address, false otherwise

- get\_mx\_ip\_addresses $domain \[$resolver\_object\] \[$sort\_by\_pref\]

    Get the IPv4 and IPv6 addresses (A and AAAA records) of all MX hosts
    for given domain.  If there are no MX hosts, then return the A and
    AAAA records of the domain itself.

    If `$sort_by_pref` is true, the addresses are returned in ascending
    order of MX preference (hosts with equal preference keep the resolver
    order).  Otherwise they are returned in the order of the DNS answer.
    Pass `undef` as `$resolver_object` to use the shared resolver.

- md\_get\_bogus\_mx\_hosts $domain

    Returns a list of "bogus" IP addresses that are in $domain's list of MX
    records.  A "bogus" IP address is loopback/private/multicast/etc.
    Both IPv4 and IPv6 addresses are checked.

- get\_ptr\_record $ip\_address \[$resolver\_object\]

    Get PTR record for given IPv4 or IPv6 address.

- md\_get\_dmarc\_record $domain

    Returns the DMARC record of a domain.

- relay\_is\_blacklisted\_multi

    Method that rerurns a hash table with one entry per original domain.
    Entries in hash will be:
    `{ $domain =<gt` $return }>, where $return is one of SERVFAIL, NXDOMAIN or
    a list of IP addresses as a dotted-quad.

- relay\_is\_blacklisted\_multi\_count

    Method that returns a number indicating how many RBLs the host
    was blacklisted in.

- relay\_is\_blacklisted\_multi\_list

    Method that returns an array indicating the domains in which
    the relay is blacklisted.

- md\_dns\_txt($resolver, $name \[, $filter\])

    Query `$name` for TXT records using the supplied `Net::DNS::Resolver`
    object.  In list context it returns every TXT string found, in scalar
    context only the first one; on any error (NXDOMAIN, SERVFAIL, no TXT
    records) it returns an empty list or `undef`.  The character-strings
    of a TXT record are concatenated without separators (RFC 7208 3.3).

    The optional `$filter` argument is a `Regexp` (e.g. `qr/^v=spf1\b/i`);
    when given, only TXT records whose text matches `$filter` are returned,
    which lets callers pick a specific record type (SPF, BIMI, ...) out of a
    domain that publishes several unrelated TXT records.

- md\_shared\_resolver()

    Returns a `Net::DNS::Resolver` (with `defnames(0)`) that is created
    once per worker process and then reused (and created again after a
    `fork()`).  It is the resolver whose answers ["md\_dns\_query"](#md_dns_query) caches.

- md\_caching\_resolver()

    Returns an object that can be used where a `Net::DNS::Resolver` is
    expected by modules that only call its `send` and `errorstring`
    methods, like `Mail::SPF::Server` (`dns_resolver` option) and
    `Mail::DKIM::DNS::resolver()`.  Lookups go through `md_dns_query` on
    the resolver returned by `md_shared_resolver`, so their answers are
    cached; `errorstring` refers to the last lookup made through the object.
    Every other method is passed to the shared resolver.

- md\_dns\_cache\_clear()

    Empties the DNS answer cache used by ["md\_dns\_query"](#md_dns_query).

- md\_dns\_query($resolver, $name, $type \[, $method \[, $nocache\]\])

    Looks up `$name`/`$type` like the `query` (default), `send` or
    `bgsend` method of `Net::DNS::Resolver`, chosen by `$method`, and with
    the same return values: a `Net::DNS::Packet` for `query` and `send`,
    a socket to pass to `bgread` for `bgsend`.

    When `$resolver` is undefined or is the object returned by
    ["md\_shared\_resolver"](#md_shared_resolver), definitive answers are cached in the worker for
    as long as their TTL allows, but never longer than five minutes:
    positive answers use the smallest TTL of the answer section and
    NXDOMAIN or empty answers are kept for one minute.  Timeouts, SERVFAIL
    and other errors are never cached.  A resolver passed in by the caller is
    used as is, with no caching.

    Nothing is cached, and the cache is not consulted, when `$nocache` is
    true or `$method` is `bgsend`.  `relay_is_blacklisted_multi` uses
    `bgsend`, so blocklist answers are always fresh.

    The returned packet may be shared with other callers and must be treated
    as read-only.
