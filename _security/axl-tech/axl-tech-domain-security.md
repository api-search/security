---
api_specs:
- filename: axl-tech-openapi-generated.yml
  format: yaml
  label: AXL API
  slug: axl-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axl-tech/openapi/_ae-authored/axl-tech-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: axl.tech
    published: true
  dnssec: true
  dnssec_validated: true
  domain: axl.tech
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Mar 10 09:49:42 2027 GMT
  host: axl.tech
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: app.axl.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AXL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AXL, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: AXL
provider_slug: axl-tech
slug: axl-tech-domain-security
source_filename: axl-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: axl.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:49:42 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: app.axl.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: axl.tech\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: axl.tech\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/axl-tech/security/axl-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Sales
- Marketing
- CRM
- Automation
---
