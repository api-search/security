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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: sendquotenow.com
  spf: true
hosts:
- cert_expires: Dec 26 04:10:03 2026 GMT
  host: sendquotenow.com
  hsts: true
  hsts_max_age: 15552000
  https: true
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
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendquotenow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 04:10:03 2026 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: sendquotenow.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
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
