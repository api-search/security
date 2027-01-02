---
api_specs:
- filename: zendit-account-api-openapi.yml
  format: yaml
  label: Zendit Account API
  slug: zendit-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-account-api-openapi.yml
- filename: zendit-brands-api-openapi.yml
  format: yaml
  label: Zendit Brands API
  slug: zendit-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-brands-api-openapi.yml
- filename: zendit-esim-api-openapi.yml
  format: yaml
  label: Zendit eSIM API
  slug: zendit-esim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-esim-api-openapi.yml
- filename: zendit-mobile-top-up-api-openapi.yml
  format: yaml
  label: Zendit Mobile Top-Up API
  slug: zendit-mobile-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-mobile-top-up-api-openapi.yml
- filename: zendit-reports-api-openapi.yml
  format: yaml
  label: Zendit Reports API
  slug: zendit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-reports-api-openapi.yml
- filename: zendit-tools-api-openapi.yml
  format: yaml
  label: Zendit Tools API
  slug: zendit-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-tools-api-openapi.yml
- filename: zendit-transactions-api-openapi.yml
  format: yaml
  label: Zendit Transactions API
  slug: zendit-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-transactions-api-openapi.yml
- filename: zendit-vouchers-api-openapi.yml
  format: yaml
  label: Zendit Vouchers API
  slug: zendit-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-vouchers-api-openapi.yml
- filename: zendit-zendit-api-openapi.yml
  format: yaml
  label: Zendit Zendit API
  slug: zendit-zendit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendit/openapi/zendit-zendit-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: zendit.io
  spf: true
hosts:
- cert_expires: Jan 25 09:32:27 2027 GMT
  host: zendit.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api.zendit.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zendit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zendit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zendit
provider_slug: zendit
slug: zendit-domain-security
source_filename: zendit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zendit.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 09:32:27 2027 GMT\n  hsts: false\n- host: api.zendit.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zendit.io\n  dnssec: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zendit/security/zendit-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- eSIM
- Gift Cards
- Mobile Top-Up
- Payments
- Prepaid
---
