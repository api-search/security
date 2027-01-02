---
api_specs:
- filename: realself-lead-sharing-asyncapi.yml
  format: yaml
  label: RealSelf Lead Sharing
  slug: realself-lead-sharing
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/realself/asyncapi/realself-lead-sharing-asyncapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: realself.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: May 22 07:33:31 2027 GMT
  host: www.realself.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 15 09:53:33 2027 GMT
  host: api.realself.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RealSelf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RealSelf, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RealSelf
provider_slug: realself
slug: realself-domain-security
source_filename: realself-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.realself.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 07:33:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.realself.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 09:53:33 2027 GMT\n  hsts: null\ndomains:\n- domain: realself.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realself/security/realself-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Aesthetics
- Marketplace
- Reviews
- Lead Generation
- Consumer Health
- Webhook
- JSON Schema
---
