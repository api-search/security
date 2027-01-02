---
api_specs:
- filename: apurata-config-api-openapi.yml
  format: yaml
  label: Apurata Config API
  slug: apurata-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apurata/openapi/apurata-config-api-openapi.yml
- filename: apurata-orders-api-openapi.yml
  format: yaml
  label: Apurata Orders API
  slug: apurata-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apurata/openapi/apurata-orders-api-openapi.yml
- filename: apurata-refunds-api-openapi.yml
  format: yaml
  label: Apurata Refunds API
  slug: apurata-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apurata/openapi/apurata-refunds-api-openapi.yml
- filename: apurata-widgets-api-openapi.yml
  format: yaml
  label: Apurata Widgets API
  slug: apurata-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apurata/openapi/apurata-widgets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apurata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May 27 07:51:39 2027 GMT
  host: apurata.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 07:51:39 2027 GMT
  host: docs.apurata.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apurata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apurata, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Apurata
provider_slug: apurata
slug: apurata-domain-security
source_filename: apurata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apurata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 07:51:39 2027 GMT\n  hsts: null\n- host: docs.apurata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 07:51:39 2027 GMT\n  hsts: false\ndomains:\n- domain: apurata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apurata/security/apurata-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Financial Services
- Fintech
- Lending
- Buy Now Pay Later
- Installment Payments
- Consumer Credit
- Payments
- E-Commerce
- Peru
- Latin America
---
