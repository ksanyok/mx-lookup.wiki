# Troubleshooting

## "has no MX records and no A record"

The domain cannot receive mail. Add the MX records from your email provider's setup guide. If the domain should not receive mail, publish a null MX: `@ MX 0 .`.

## "is a CNAME"

Point the MX directly to the host name your provider gave you, not to an alias you created with a CNAME.

## "does not resolve to any IP address"

Usually a typo in the MX value or a trailing dot problem: in many DNS panels `mx.provider.com` without a final dot gets your domain appended (`mx.provider.com.example.com`).

## DNS errors (ETIMEOUT, ESERVFAIL)

The authoritative servers did not answer. Retry, or pass a custom resolver when using the library.

## Still stuck?

Open an [issue](https://github.com/ksanyok/mx-lookup/issues/new/choose) with the command, the output (`--json` if possible) and your Node.js version — or compare with the [online version](https://promopilot.link/en/tools/mx-lookup.php?utm_source=github&utm_medium=repo&utm_campaign=tools&utm_content=mx-lookup).
