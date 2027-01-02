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
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: zerodust.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 15:46:59 2027 GMT
  host: zerodust.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 15:46:59 2027 GMT
  host: www.zerodust.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 11 08:40:11 2027 GMT
  host: api.zerodust.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZeroDust Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZeroDust, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ZeroDust
provider_slug: zerodust-xyz
slug: zerodust-xyz-domain-security
source_filename: zerodust-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zerodust.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.zerodust.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zerodust.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 08:40:11 2027 GMT\n  hsts: null\ndomains:\n- domain: zerodust.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n \
  \ - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zerodust-xyz/security/zerodust-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Wallets
- Sweep
- DeFi
- Zero Dust
---
