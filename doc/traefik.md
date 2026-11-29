# Traefik configuration

## Table of content

* [Use custom ACME provider](#use-custom-acme-provider)
* [Several DNS providers](#several-dns-providers)
* [Wildcard certificate](#wildcard-certificate)

## Use custom ACME provider

In order to use something else than the default HTTP challenge, you can set the variable ``TRAEFIK_CUSTOM_ACME_RESOLVER`` to the provider you want to use ([list of provider codes is here](https://doc.traefik.io/traefik/https/acme/#providers)) (e.g. ``cloudflare``) in your ``.env``.

Then, configure the required environment variables (listed in the above referenced list) in your ``services/traefik/custom/service.env`` file (see [its sample](../services/traefik/service.sample.env)).
For example, with Cloudflare you should *at least* set both ``CF_API_EMAIL`` and ``CF_API_KEY``.

Then, the usual:

```sh
./run-seedbox.sh
```

## Several DNS providers

If you have [several domains](configuration.md#several-domains) managed by different DNS providers, set the provider of each additional domain with ``acmeResolver`` in ``config.yaml``:

```yaml
domains:
  otherdomain.com:
    acmeResolver: ovh
```

The script adds a certificate resolver for each provider (``le-ovh`` here) to the generated ``traefik.yaml``. It has the same settings as your ``le`` resolver (storage, email...), only the challenge changes. Put the variables of all your providers in ``services/traefik/custom/service.env``: they have different names (``CF_*`` for Cloudflare, ``OVH_*`` for OVH...), so they do not conflict.

> Two domains on two accounts of the **same** provider cannot have different variables. Use a token which can manage both domains instead (most providers support it, Cloudflare for example with an API token restricted to these two zones).

## Wildcard certificate

By default, Traefik asks for one certificate per host. A wildcard certificate (``*.yourdomain.com``) covers all subdomains at once: it is needed by the [Netbird proxy](apps/netbird.md), and hides the list of your hosts from the public certificate logs. Ask for it in ``config.yaml``, for your main domain and for your other domains:

```yaml
domains:
  ${TRAEFIK_DOMAIN}:
    wildcard: true
  otherdomain.com:
    wildcard: true
```

A wildcard certificate needs a DNS challenge (``TRAEFIK_CUSTOM_ACME_RESOLVER``, or ``acmeResolver`` of the domain). The script generates a router which only exists to ask for it (``wildcard-certificate-<domain>`` in ``services/traefik/generated-config/dynamic/domains.yaml``), and Traefik then uses it for every host of the domain.

> Traefik ignores its command line arguments as soon as it has a configuration file (``traefik.yaml``): arguments such as ``--entrypoints.secure.http.tls.domains[0].main=...`` in a ``compose.override.yaml`` have no effect. Use ``wildcard`` instead, and remove them. For the same reason, ``ACME_MAIL`` is now written by the script in the generated ``traefik.yaml``.
