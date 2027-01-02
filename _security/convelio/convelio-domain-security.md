---
api_specs:
- filename: convelio-shipping-api-openapi.yml
  format: yaml
  label: Convelio Shipping API
  slug: convelio-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convelio/openapi/convelio-shipping-api-openapi.yml
- filename: convelio-webhook-api-openapi.yml
  format: yaml
  label: Convelio Webhook API
  slug: convelio-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convelio/openapi/convelio-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: convelio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  2 10:10:57 2027 GMT
  host: www.convelio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 11:09:40 2027 GMT
  host: developers.convelio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 06:13:59 2027 GMT
  host: api.convelio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Convelio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Convelio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Convelio
provider_slug: convelio
slug: convelio-domain-security
source_filename: convelio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.convelio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:10:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.convelio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:09:40 2027 GMT\n  hsts: false\n- host: api.convelio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 06:13:59 2027 GMT\n  hsts: null\ndomains:\n- domain: convelio.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/convelio/security/convelio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Logistics
- Shipping
- Fine Art
- Freight
- E-Commerce
- Quotes
- Webhook
- Customs
- Insurance
---
