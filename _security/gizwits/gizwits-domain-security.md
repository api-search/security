---
api_specs:
- filename: gizwits-openapi-generated.yml
  format: yaml
  label: Gizwits API
  slug: gizwits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gizwits/openapi/_ae-authored/gizwits-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gizwits.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 14 01:41:09 2027 GMT
  host: iot.gizwits.com
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 14 01:41:09 2027 GMT
  host: docs.gizwits.com
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: api.gizwits.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gizwits Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gizwits, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Gizwits
provider_slug: gizwits
slug: gizwits-domain-security
source_filename: gizwits-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iot.gizwits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 01:41:09 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\n- host: docs.gizwits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 01:41:09 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\n- host: api.gizwits.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gizwits.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gizwits/security/gizwits-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- IoT
- Platform
- Device Management
- Cloud
---
