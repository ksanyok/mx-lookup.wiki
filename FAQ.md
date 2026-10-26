# FAQ

## What does the priority number mean?

Senders try the MX with the lowest number first and fall back to higher numbers if it does not answer. Records with the same priority share the load.

## Can an MX record point to an IP address?

No. An MX must name a host that has A/AAAA records. Some DNS panels accept an IP, but many senders will refuse to deliver.

## What is a null MX?

A single record `0 .` (RFC 7505) that says the domain does not accept email at all. It is the right choice for domains that only send or are not used for mail; senders then bounce immediately instead of retrying for days.

## Do I need a backup MX?

Not with hosted providers like Google or Microsoft — their single host name is backed by many servers. For self-hosted mail a second MX at a higher number helps during outages.

## Why is the provider shown as unknown?

The MX host does not match any of the built-in providers — usually self-hosted mail or a small hosting company. Pull requests adding providers to `src/providers.js` are welcome.
