---
api_specs:
- filename: agent-diff-diffs-api-openapi.yml
  format: yaml
  label: Agent Diff Diffs API
  slug: agent-diff-diffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-diff/openapi/agent-diff-diffs-api-openapi.yml
- filename: agent-diff-sandboxes-api-openapi.yml
  format: yaml
  label: Agent Diff Sandboxes API
  slug: agent-diff-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-diff/openapi/agent-diff-sandboxes-api-openapi.yml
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
  domain: agentdiff.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 07:27:16 2027 GMT
  host: agentdiff.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:14:54 2027 GMT
  host: www.agentdiff.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 13:11:05 2027 GMT
  host: api.agentdiff.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agent Diff Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Diff, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Agent Diff
provider_slug: agent-diff
slug: agent-diff-domain-security
source_filename: agent-diff-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentdiff.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:27:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.agentdiff.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:14:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.agentdiff.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:11:05 2027 GMT\n  hsts: null\ndomains:\n- domain: agentdiff.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agent-diff/security/agent-diff-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Testing
- AI Agents
- Sandboxing
- API Diffing
- Developer Tools
---
