---
api_specs:
- filename: tru-stock-ai-openapi-generated.yml
  format: yaml
  label: Tru-Stock AI API
  slug: tru-stock-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tru-stock-ai/openapi/_ae-authored/tru-stock-ai-openapi-generated.yml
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
  domain: tru-stock.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 23:17:16 2027 GMT
  host: tru-stock.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 22:16:53 2027 GMT
  host: www.tru-stock.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tru-Stock AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tru-Stock AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tru-Stock AI
provider_slug: tru-stock-ai
slug: tru-stock-ai-domain-security
source_filename: tru-stock-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tru-stock.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:17:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.tru-stock.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 22:16:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tru-stock.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tru-stock-ai/security/tru-stock-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Inventory
- Artificial Intelligence
- Distribution
- Software
---
