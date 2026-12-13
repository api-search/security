---
api_specs:
- filename: zerodust-xyz-balances-api-openapi.yml
  format: yaml
  label: ZeroDust Balances API
  slug: zerodust-xyz-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-balances-api-openapi.yml
- filename: zerodust-xyz-chains-api-openapi.yml
  format: yaml
  label: ZeroDust Chains API
  slug: zerodust-xyz-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-chains-api-openapi.yml
- filename: zerodust-xyz-erc8004-api-openapi.yml
  format: yaml
  label: ZeroDust Erc8004 API
  slug: zerodust-xyz-erc8004-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-erc8004-api-openapi.yml
- filename: zerodust-xyz-health-api-openapi.yml
  format: yaml
  label: ZeroDust Health API
  slug: zerodust-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-health-api-openapi.yml
- filename: zerodust-xyz-prices-api-openapi.yml
  format: yaml
  label: ZeroDust Prices API
  slug: zerodust-xyz-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-prices-api-openapi.yml
- filename: zerodust-xyz-quote-api-openapi.yml
  format: yaml
  label: ZeroDust Quote API
  slug: zerodust-xyz-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-quote-api-openapi.yml
- filename: zerodust-xyz-reports-api-openapi.yml
  format: yaml
  label: ZeroDust Reports API
  slug: zerodust-xyz-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-reports-api-openapi.yml
- filename: zerodust-xyz-sweep-api-openapi.yml
  format: yaml
  label: ZeroDust Sweep API
  slug: zerodust-xyz-sweep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-sweep-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: zerodust.xyz
  spf: true
hosts:
- cert_expires: Jan 31 15:46:59 2027 GMT
  host: zerodust.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ZeroDust Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZeroDust, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ZeroDust
provider_slug: zerodust-xyz
slug: zerodust-xyz-domain-security
source_filename: zerodust-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zerodust.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zerodust.xyz\n  dnssec: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zerodust-xyz/security/zerodust-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Wallets
- Sweep
- DeFi
- Zero Dust
---
