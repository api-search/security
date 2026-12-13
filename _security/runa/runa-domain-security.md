---
api_specs:
- filename: runa-balance-api-openapi.yml
  format: yaml
  label: Runa Balance API
  slug: runa-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runa/openapi/runa-balance-api-openapi.yml
- filename: runa-orders-api-openapi.yml
  format: yaml
  label: Runa Orders API
  slug: runa-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runa/openapi/runa-orders-api-openapi.yml
- filename: runa-products-api-openapi.yml
  format: yaml
  label: Runa Products API
  slug: runa-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runa/openapi/runa-products-api-openapi.yml
- filename: runa-utilities-api-openapi.yml
  format: yaml
  label: Runa Utilities API
  slug: runa-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runa/openapi/runa-utilities-api-openapi.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:eng-team@runa.io"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: runa.io
  spf: true
hosts:
- cert_expires: Jan 31 16:38:22 2027 GMT
  host: www.runa.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 16:39:27 2027 GMT
  host: developer.runa.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  3 10:24:28 2027 GMT
  host: api.runa.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Runa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Runa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Runa
provider_slug: runa
slug: runa-domain-security
source_filename: runa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.runa.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:38:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.runa.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 16:39:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.runa.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:24:28 2027 GMT\n  hsts: null\ndomains:\n- domain: runa.io\n  dnssec: true\n  caa:\n  - 0 iodef \"mailto:eng-team@runa.io\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runa/security/runa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Gift Cards
- Rewards
- Payments
- Incentives
- Payouts
- Loyalty & Incentives
---
