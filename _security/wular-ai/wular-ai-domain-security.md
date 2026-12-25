---
api_specs:
- filename: wular-ai-events-api-openapi.yml
  format: yaml
  label: Wular Events API
  slug: wular-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-events-api-openapi.yml
- filename: wular-ai-me-api-openapi.yml
  format: yaml
  label: Wular Me API
  slug: wular-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-me-api-openapi.yml
- filename: wular-ai-organizations-api-openapi.yml
  format: yaml
  label: Wular Organizations API
  slug: wular-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-organizations-api-openapi.yml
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
  domain: wular.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 23:22:29 2027 GMT
  host: wular.ai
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
name: Wular Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wular, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wular
provider_slug: wular-ai
slug: wular-ai-domain-security
source_filename: wular-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wular.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:22:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wular.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wular-ai/security/wular-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Authentication
- OpenID Connect
- Identity
- AI Agents
- MCP
- Data Platform
- Self-Hosted
---
