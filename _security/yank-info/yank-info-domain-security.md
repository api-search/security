---
api_specs:
- filename: yank-info-library-api-openapi.yml
  format: yaml
  label: Yank Library API
  slug: yank-info-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yank-info/openapi/yank-info-library-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yank.info
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 17:56:33 2027 GMT
  host: yank.info
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Yank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Yank
provider_slug: yank-info
slug: yank-info-domain-security
source_filename: yank-info-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yank.info\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:56:33 2027 GMT\n  hsts: null\ndomains:\n- domain: yank.info\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yank-info/security/yank-info-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Media
- Tool
- Content
- Summarization
- Artificial Intelligence
---
