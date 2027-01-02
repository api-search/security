---
api_specs:
- filename: axiomai-openapi-generated.yml
  format: yaml
  label: Axiom.ai API
  slug: axiomai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axiomai/openapi/_ae-authored/axiomai-openapi-generated.yml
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
  domain: axiom.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar  3 15:41:46 2027 GMT
  host: axiom.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 15:41:46 2027 GMT
  host: lar.axiom.ai
  hsts: true
  hsts_max_age: 63115200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Axiom.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axiom.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Axiom.ai
provider_slug: axiomai
slug: axiomai-domain-security
source_filename: axiomai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: axiom.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:41:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: lar.axiom.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  3 15:41:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63115200\ndomains:\n- domain: axiom.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axiomai/security/axiomai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automation
- No-Code
- Web Scraping
- Artificial Intelligence
---
