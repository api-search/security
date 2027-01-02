---
api_specs:
- filename: sendquotenow-com-invoices-api-openapi.yml
  format: yaml
  label: SendQuoteNow Invoices API
  slug: sendquotenow-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendquotenow-com/openapi/sendquotenow-com-invoices-api-openapi.yml
- filename: sendquotenow-com-quotes-api-openapi.yml
  format: yaml
  label: SendQuoteNow Quotes API
  slug: sendquotenow-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendquotenow-com/openapi/sendquotenow-com-quotes-api-openapi.yml
- filename: sendquotenow-com-x402-api-openapi.yml
  format: yaml
  label: SendQuoteNow X402 API
  slug: sendquotenow-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendquotenow-com/openapi/sendquotenow-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: sendquotenow.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 07:09:03 2027 GMT
  host: sendquotenow.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SendQuoteNow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SendQuoteNow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SendQuoteNow
provider_slug: sendquotenow-com
slug: sendquotenow-com-domain-security
source_filename: sendquotenow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendquotenow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 07:09:03 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: sendquotenow.com\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendquotenow-com/security/sendquotenow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Quote Generator
- Invoicing
- Contractors
- Service Businesses
- Mobile
- Multi-Currency
---
