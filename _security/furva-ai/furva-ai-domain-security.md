---
api_specs:
- filename: furva-ai-openapi-generated.yml
  format: yaml
  label: Furva API
  slug: furva-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/furva-ai/openapi/_ae-authored/furva-ai-openapi-generated.yml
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
  domain: furva.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan  9 06:41:12 2027 GMT
  host: furva.ai
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 02:59:47 2027 GMT
  host: app.furva.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 14:40:39 2027 GMT
  host: mcp.furva.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Furva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Furva, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Furva
provider_slug: furva-ai
slug: furva-ai-domain-security
source_filename: furva-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: furva.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 06:41:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: app.furva.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:59:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.furva.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 14:40:39 2027 GMT\n  hsts: null\ndomains:\n- domain: furva.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/furva-ai/security/furva-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pet Health
- Artificial Intelligence
- Veterinary
- Biomarkers
- Health Analytics
---
