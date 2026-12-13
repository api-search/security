---
api_specs:
- filename: onafriq-openapi-generated.yml
  format: yaml
  label: Onafriq API
  slug: onafriq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onafriq/openapi/_ae-authored/onafriq-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: onafriq.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: mfsafrica.com
  spf: false
hosts:
- cert_expires: Mar  4 03:06:18 2027 GMT
  host: onafriq.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 12 18:01:45 2027 GMT
  host: developers.onafriq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- host: developer.mfsafrica.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Onafriq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Onafriq, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Onafriq
provider_slug: onafriq
slug: onafriq-domain-security
source_filename: onafriq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onafriq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:06:18 2027 GMT\n  hsts: false\n- host: developers.onafriq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:01:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.mfsafrica.com\n  https: false\ndomains:\n- domain: onafriq.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: mfsafrica.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onafriq/security/onafriq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Mobile Money
- Remittances
- Cross-Border Payments
- Disbursements
- Payouts
- Collection
- Bank Transfers
- Card Issuance
- Agent Banking
- Treasury
- Foreign Exchange
- Webhook
- Africa
- Fintech
- Financial Services
- MFS Africa
- Onafriq
- Baxi
---
