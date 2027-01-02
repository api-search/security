---
api_specs:
- filename: replyargus-com-openapi-generated.yml
  format: yaml
  label: Reply Argus API
  slug: replyargus-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyargus-com/openapi/_ae-authored/replyargus-com-openapi-generated.yml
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
  domain: replyargus.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 13:59:39 2027 GMT
  host: www.replyargus.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reply Argus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reply Argus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reply Argus
provider_slug: replyargus-com
slug: replyargus-com-domain-security
source_filename: replyargus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.replyargus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:59:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: replyargus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/replyargus-com/security/replyargus-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- App Review Management
- Artificial Intelligence
- Mobile App
- Customer Service
---
