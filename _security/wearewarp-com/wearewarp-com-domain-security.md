---
api_specs:
- filename: wearewarp-com-freight-openapi.json
  format: json
  label: WARP API Documentation Freight API
  slug: warp-api-documentation-freight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wearewarp-com/openapi/_original/wearewarp-com-freight-openapi.json
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wearewarp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 13 20:43:54 2027 GMT
  host: wearewarp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 11:03:18 2027 GMT
  host: developer.wearewarp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 11:03:18 2027 GMT
  host: gw.wearewarp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WARP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WARP, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WARP
provider_slug: wearewarp-com
slug: wearewarp-com-domain-security
source_filename: wearewarp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wearewarp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:43:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.wearewarp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:03:18 2027 GMT\n  hsts: false\n- host: gw.wearewarp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:03:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wearewarp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wearewarp-com/security/wearewarp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freight
- LTL
- FTL
- Logistics
- Shipping
- Warehousing
- Supply Chain
---
