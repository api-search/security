---
api_specs:
- filename: bareun-ai-openapi-generated.yml
  format: yaml
  label: Bareun AI API
  slug: bareun-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bareun-ai/openapi/_ae-authored/bareun-ai-openapi-generated.yml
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
  domain: bareun.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 06:06:15 2027 GMT
  host: bareun.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 06:06:15 2027 GMT
  host: api.bareun.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bareun AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bareun AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bareun AI
provider_slug: bareun-ai
slug: bareun-ai-domain-security
source_filename: bareun-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bareun.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:06:15 2027 GMT\n  hsts: false\n- host: api.bareun.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:06:15 2027 GMT\n  hsts: false\ndomains:\n- domain: bareun.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bareun-ai/security/bareun-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Korean
- Spellchecking
- Grammar
- Artificial Intelligence
- Language Tools
- Company
---
