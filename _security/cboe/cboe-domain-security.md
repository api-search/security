---
api_specs:
- filename: cboe-openapi-generated.yml
  format: yaml
  label: Cboe Global Markets API
  slug: cboe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cboe/openapi/_ae-authored/cboe-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: cboe.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: livevol.com
  spf: true
hosts:
- cert_expires: Feb 14 20:09:24 2027 GMT
  host: www.cboe.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 26 17:51:22 2027 GMT
  host: api.livevol.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 18 14:35:22 2027 GMT
  host: cdn.cboe.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cboe Global Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cboe Global Markets, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cboe Global Markets
provider_slug: cboe
slug: cboe-domain-security
source_filename: cboe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cboe.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:09:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.livevol.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:51:22 2027 GMT\n  hsts: false\n- host: cdn.cboe.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:35:22 2027 GMT\n  hsts: null\ndomains:\n- domain: cboe.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: livevol.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cboe/security/cboe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Market Data
- Options
- Stocks
- Derivatives
- Volatility
- Financial Markets
- Exchange
- Trading
---
