---
api_specs:
- filename: vidtl-com-openapi-generated.yml
  format: yaml
  label: VidTL API
  slug: vidtl-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidtl-com/openapi/_ae-authored/vidtl-com-openapi-generated.yml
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
  domain: vidtl.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 23:51:36 2027 GMT
  host: vidtl.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VidTL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VidTL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VidTL
provider_slug: vidtl-com
slug: vidtl-com-domain-security
source_filename: vidtl-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vidtl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:51:36 2027 GMT\n  hsts: false\ndomains:\n- domain: vidtl.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidtl-com/security/vidtl-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video Editing
- Artificial Intelligence
- Software-as-a-Service
- Free Tier
---
