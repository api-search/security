---
api_specs:
- filename: vaero-files-api-openapi.yml
  format: yaml
  label: Vaero Files API
  slug: vaero-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaero/openapi/vaero-files-api-openapi.yml
- filename: vaero-fine-tuning-api-openapi.yml
  format: yaml
  label: Vaero Fine Tuning API
  slug: vaero-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaero/openapi/vaero-fine-tuning-api-openapi.yml
- filename: vaero-styling-api-openapi.yml
  format: yaml
  label: Vaero Styling API
  slug: vaero-styling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaero/openapi/vaero-styling-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vaero.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: vaero.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vaero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vaero, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vaero
provider_slug: vaero
slug: vaero-domain-security
source_filename: vaero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vaero.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vaero.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vaero/security/vaero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Content Marketing
- Generative AI
- Brand Voice
- Writing
- Y Combinator
---
