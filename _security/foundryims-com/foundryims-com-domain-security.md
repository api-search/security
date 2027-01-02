---
api_specs:
- filename: foundryims-com-storefront-api-openapi.yml
  format: yaml
  label: Foundry IMS Storefront API
  slug: foundryims-com-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundryims-com/openapi/foundryims-com-storefront-api-openapi.yml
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
  domain: foundryims.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 23:29:39 2027 GMT
  host: foundryims.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 28 17:32:33 2027 GMT
  host: api.foundryims.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Foundry IMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foundry IMS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Foundry IMS
provider_slug: foundryims-com
slug: foundryims-com-domain-security
source_filename: foundryims-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foundryims.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:29:39 2027 GMT\n  hsts: null\n- host: api.foundryims.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 17:32:33 2027 GMT\n  hsts: null\ndomains:\n- domain: foundryims.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foundryims-com/security/foundryims-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Inventory
- E-Commerce
- Software-as-a-Service
- Integration
---
