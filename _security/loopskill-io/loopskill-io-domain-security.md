---
api_specs:
- filename: loopskill-io-openapi-generated.yml
  format: yaml
  label: LoopSkill REST API
  slug: loopskill-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopskill-io/openapi/_ae-authored/loopskill-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loopskill.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 24 19:05:19 2027 GMT
  host: loopskill.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LoopSkill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoopSkill, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LoopSkill
provider_slug: loopskill-io
slug: loopskill-io-domain-security
source_filename: loopskill-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loopskill.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 19:05:19 2027 GMT\n  hsts: false\ndomains:\n- domain: loopskill.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loopskill-io/security/loopskill-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Agents
- Agent Skills
- MCP
- Marketplace
- Developer Tools
- Open Source
- Registry
---
