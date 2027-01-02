---
api_specs:
- filename: palomma-facturas-api-openapi.yml
  format: yaml
  label: Palomma Facturas API
  slug: palomma-facturas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palomma/openapi/palomma-facturas-api-openapi.yml
- filename: palomma-invoices-api-openapi.yml
  format: yaml
  label: Palomma Invoices API
  slug: palomma-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palomma/openapi/palomma-invoices-api-openapi.yml
- filename: palomma-liquidaciones-api-openapi.yml
  format: yaml
  label: Palomma Liquidaciones API
  slug: palomma-liquidaciones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palomma/openapi/palomma-liquidaciones-api-openapi.yml
- filename: palomma-settlements-api-openapi.yml
  format: yaml
  label: Palomma Settlements API
  slug: palomma-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palomma/openapi/palomma-settlements-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: palomma.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Feb 20 14:04:00 2027 GMT
  host: www.palomma.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Palomma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Palomma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Palomma
provider_slug: palomma
slug: palomma-domain-security
source_filename: palomma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.palomma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:04:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: palomma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/palomma/security/palomma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Real Estate
- Rent Collection
- Invoices
- Settlement
- Colombia
- Fintech
- Webhook
---
