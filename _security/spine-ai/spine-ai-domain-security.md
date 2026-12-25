---
api_specs:
- filename: spine-ai-canvas-api-openapi.yml
  format: yaml
  label: Spine AI Canvas API
  slug: spine-ai-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spine-ai/openapi/spine-ai-canvas-api-openapi.yml
- filename: spine-ai-runs-api-openapi.yml
  format: yaml
  label: Spine AI Runs API
  slug: spine-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spine-ai/openapi/spine-ai-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getspine.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 13 08:41:53 2027 GMT
  host: www.getspine.ai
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
name: Spine AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spine AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spine AI
provider_slug: spine-ai
slug: spine-ai-domain-security
source_filename: spine-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getspine.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 08:41:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getspine.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spine-ai/security/spine-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Multi-Agent Systems
- Deep Research
- Workflow Automation
- Document Generation
---
