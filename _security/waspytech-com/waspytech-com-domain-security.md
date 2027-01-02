---
api_specs:
- filename: waspytech-com-openapi-generated.yml
  format: yaml
  label: waspytech-com API
  slug: waspytech-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waspytech-com/openapi/_ae-authored/waspytech-com-openapi-generated.yml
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
  domain: waspytech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 06:03:11 2027 GMT
  host: waspytech.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 16:19:38 2027 GMT
  host: docs.waspytech.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 05:28:56 2027 GMT
  host: api.waspytech.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: waspytech-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for waspytech-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: waspytech-com
provider_slug: waspytech-com
slug: waspytech-com-domain-security
source_filename: waspytech-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: waspytech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 06:03:11 2027 GMT\n  hsts: false\n- host: docs.waspytech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 16:19:38 2027 GMT\n  hsts: false\n- host: api.waspytech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:28:56 2027 GMT\n  hsts: null\ndomains:\n- domain: waspytech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/waspytech-com/security/waspytech-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- CRM
- WhatsApp
- Messaging
- Software-as-a-Service
---
