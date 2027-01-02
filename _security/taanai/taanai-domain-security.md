---
api_specs:
- filename: taanai-files-api-openapi.yml
  format: yaml
  label: Taan.ai Files API
  slug: taanai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taanai/openapi/taanai-files-api-openapi.yml
- filename: taanai-generations-api-openapi.yml
  format: yaml
  label: Taan.ai Generations API
  slug: taanai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taanai/openapi/taanai-generations-api-openapi.yml
- filename: taanai-identity-api-openapi.yml
  format: yaml
  label: Taan.ai Identity API
  slug: taanai-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taanai/openapi/taanai-identity-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: taan.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 19:49:06 2027 GMT
  host: taan.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taan.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taan.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Taan.ai
provider_slug: taanai
slug: taanai-domain-security
source_filename: taanai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taan.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:49:06 2027 GMT\n  hsts: false\ndomains:\n- domain: taan.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taanai/security/taanai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Music
- Audio
- Generative AI
- MCP
---
