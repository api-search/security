---
api_specs:
- filename: yg3-ai-openapi-generated.yml
  format: yaml
  label: YG3 API
  slug: yg3-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yg3-ai/openapi/_ae-authored/yg3-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yg3.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 11:14:44 2027 GMT
  host: yg3.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 22:10:15 2027 GMT
  host: www.yg3.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 07:23:51 2027 GMT
  host: agency.yg3.ai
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
name: YG3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YG3, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: YG3
provider_slug: yg3-ai
slug: yg3-ai-domain-security
source_filename: yg3-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yg3.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:14:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.yg3.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:10:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: agency.yg3.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:23:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: yg3.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yg3-ai/security/yg3-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Artificial Intelligence
- Software-as-a-Service
- Local Business
---
