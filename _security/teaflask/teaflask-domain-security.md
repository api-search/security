---
api_specs:
- filename: teaflask-authed-api-openapi.yml
  format: yaml
  label: Teaflask Authed API
  slug: teaflask-authed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teaflask/openapi/teaflask-authed-api-openapi.yml
- filename: teaflask-public-api-openapi.yml
  format: yaml
  label: Teaflask Public API
  slug: teaflask-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teaflask/openapi/teaflask-public-api-openapi.yml
- filename: teaflask-webhooks-api-openapi.yml
  format: yaml
  label: Teaflask Webhooks API
  slug: teaflask-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teaflask/openapi/teaflask-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: teaflask.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: May  6 22:29:01 2027 GMT
  host: teaflask.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Teaflask Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teaflask, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Teaflask
provider_slug: teaflask
slug: teaflask-domain-security
source_filename: teaflask-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teaflask.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 22:29:01 2027 GMT\n  hsts: false\ndomains:\n- domain: teaflask.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teaflask/security/teaflask-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Agents
- Artificial Intelligence
- Documentation
- Developer Tools
- MCP
- Embedded Assistants
- Software-as-a-Service
---
