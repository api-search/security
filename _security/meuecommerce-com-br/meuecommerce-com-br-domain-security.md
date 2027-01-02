---
api_specs:
- filename: meuecommerce-com-br-rates-api-openapi.yml
  format: yaml
  label: Meu Ecommerce Rates API
  slug: meuecommerce-com-br-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meuecommerce-com-br/openapi/meuecommerce-com-br-rates-api-openapi.yml
- filename: meuecommerce-com-br-tracking-api-openapi.yml
  format: yaml
  label: Meu Ecommerce Tracking API
  slug: meuecommerce-com-br-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meuecommerce-com-br/openapi/meuecommerce-com-br-tracking-api-openapi.yml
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
  dnssec_validated: true
  domain: meuecommerce.com.br
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 23:39:42 2027 GMT
  host: meuecommerce.com.br
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:34:21 2027 GMT
  host: dev.meuecommerce.com.br
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 11:46:03 2027 GMT
  host: api.meuecommerce.com.br
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Meu Ecommerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meu Ecommerce, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Meu Ecommerce
provider_slug: meuecommerce-com-br
slug: meuecommerce-com-br-domain-security
source_filename: meuecommerce-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meuecommerce.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:39:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.meuecommerce.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:34:21 2027 GMT\n  hsts: false\n- host: api.meuecommerce.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:46:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: meuecommerce.com.br\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meuecommerce-com-br/security/meuecommerce-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Shipping
- Tracking
- Installments
- E‑commerce Apps
- AI Integration
---
