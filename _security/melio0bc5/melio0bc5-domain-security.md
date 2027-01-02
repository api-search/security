---
api_specs:
- filename: melio0bc5-accounts-api-openapi.yml
  format: yaml
  label: Melio Accounts API
  slug: melio0bc5-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-accounts-api-openapi.yml
- filename: melio0bc5-attachments-api-openapi.yml
  format: yaml
  label: Melio Attachments API
  slug: melio0bc5-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-attachments-api-openapi.yml
- filename: melio0bc5-entities-api-openapi.yml
  format: yaml
  label: Melio Entities API
  slug: melio0bc5-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-entities-api-openapi.yml
- filename: melio0bc5-payments-api-openapi.yml
  format: yaml
  label: Melio Payments API
  slug: melio0bc5-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-payments-api-openapi.yml
- filename: melio0bc5-tools-api-openapi.yml
  format: yaml
  label: Melio Tools API
  slug: melio0bc5-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melio0bc5/openapi/melio0bc5-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: melio.com
  spf: true
hosts:
- cert_expires: Feb 15 11:22:46 2027 GMT
  host: melio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Melio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Melio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Melio
provider_slug: melio0bc5
slug: melio0bc5-domain-security
source_filename: melio0bc5-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: melio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:22:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: melio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/melio0bc5/security/melio0bc5-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Accounts Payable
- Accounts Receivable
- Expense Management
- B2B Payouts
- Business Finance
---
