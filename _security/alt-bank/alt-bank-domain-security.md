---
api_specs:
- filename: alt-bank-underwriting-api-openapi.yml
  format: yaml
  label: Alt Bank Underwriting API
  slug: alt-bank-underwriting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alt-bank/openapi/alt-bank-underwriting-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: altbank.ai
  spf: true
hosts:
- cert_expires: Feb 11 11:45:33 2027 GMT
  host: altbank.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  2 08:41:20 2027 GMT
  host: developers.altbank.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 11 11:45:33 2027 GMT
  host: guard.altbank.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Alt Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alt Bank, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Alt Bank
provider_slug: alt-bank
slug: alt-bank-domain-security
source_filename: alt-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: altbank.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:45:33 2027 GMT\n  hsts: false\n- host: developers.altbank.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 08:41:20 2027 GMT\n  hsts: false\n- host: guard.altbank.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:45:33 2027 GMT\n  hsts: null\ndomains:\n- domain: altbank.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alt-bank/security/alt-bank-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Fintech
- Banking
- Credit
- Underwriting
- Credit Cards
- Payments
- KYC
- Risk Management
- Brazil
- Financial Inclusion
- Banking as a Service
---
