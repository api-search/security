---
api_specs:
- filename: vijil-agent-environment-api-openapi.yml
  format: yaml
  label: Vijil Agent Environment API
  slug: vijil-agent-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-agent-environment-api-openapi.yml
- filename: vijil-diamond-api-openapi.yml
  format: yaml
  label: Vijil Diamond API
  slug: vijil-diamond-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-diamond-api-openapi.yml
- filename: vijil-dome-api-openapi.yml
  format: yaml
  label: Vijil Dome API
  slug: vijil-dome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-dome-api-openapi.yml
- filename: vijil-red-team-api-openapi.yml
  format: yaml
  label: Vijil Red Team API
  slug: vijil-red-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-red-team-api-openapi.yml
- filename: vijil-teams-api-openapi.yml
  format: yaml
  label: Vijil Teams API
  slug: vijil-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-teams-api-openapi.yml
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
  domain: vijil.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: vijil.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 17:35:55 2027 GMT
  host: docs.vijil.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 00:34:31 2027 GMT
  host: console-api.vijil.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vijil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vijil, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vijil
provider_slug: vijil
slug: vijil-domain-security
source_filename: vijil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vijil.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: false\n- host: docs.vijil.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:35:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: console-api.vijil.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 10 00:34:31 2027 GMT\n  hsts: false\ndomains:\n- domain: vijil.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vijil/security/vijil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Security
- AI Safety
- Trust
- Red Teaming
- Guardrails
- LLM Security
- Evaluation
- Observability
- MCP
---
