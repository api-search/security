---
api_specs:
- filename: traxer-ai-diagnostics-api-openapi.yml
  format: yaml
  label: Traxer Diagnostics API
  slug: traxer-ai-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-diagnostics-api-openapi.yml
- filename: traxer-ai-fitment-api-openapi.yml
  format: yaml
  label: Traxer Fitment API
  slug: traxer-ai-fitment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-fitment-api-openapi.yml
- filename: traxer-ai-identity-api-openapi.yml
  format: yaml
  label: Traxer Identity API
  slug: traxer-ai-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-identity-api-openapi.yml
- filename: traxer-ai-machines-api-openapi.yml
  format: yaml
  label: Traxer Machines API
  slug: traxer-ai-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-machines-api-openapi.yml
- filename: traxer-ai-manuals-api-openapi.yml
  format: yaml
  label: Traxer Manuals API
  slug: traxer-ai-manuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-manuals-api-openapi.yml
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
  domain: traxer.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 01:14:26 2027 GMT
  host: traxer.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Traxer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traxer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Traxer
provider_slug: traxer-ai
slug: traxer-ai-domain-security
source_filename: traxer-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traxer.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:14:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: traxer.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traxer-ai/security/traxer-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Power-Sports
- Automotive
- Vehicle Data
- Diagnostics
- Recalls
- MCP
- AI Agents
---
