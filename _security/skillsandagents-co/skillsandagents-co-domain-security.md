---
api_specs:
- filename: skillsandagents-co-agents-api-openapi.yml
  format: yaml
  label: Skills & Agents Agents API
  slug: skillsandagents-co-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-agents-api-openapi.yml
- filename: skillsandagents-co-index-json-api-openapi.yml
  format: yaml
  label: Skills & Agents Index.json API
  slug: skillsandagents-co-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-index-json-api-openapi.yml
- filename: skillsandagents-co-plugins-api-openapi.yml
  format: yaml
  label: Skills & Agents Plugins API
  slug: skillsandagents-co-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-plugins-api-openapi.yml
- filename: skillsandagents-co-search-api-openapi.yml
  format: yaml
  label: Skills & Agents Search API
  slug: skillsandagents-co-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-search-api-openapi.yml
- filename: skillsandagents-co-skills-api-openapi.yml
  format: yaml
  label: Skills & Agents Skills API
  slug: skillsandagents-co-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-skills-api-openapi.yml
- filename: skillsandagents-co-well-known-api-openapi.yml
  format: yaml
  label: Skills & Agents .well Known API
  slug: skillsandagents-co-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skillsandagents.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 05:38:18 2027 GMT
  host: skillsandagents.co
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
- cert_expires: Mar  4 19:56:52 2027 GMT
  host: app.skillsandagents.co
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Skills & Agents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skills & Agents, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Skills & Agents
provider_slug: skillsandagents-co
slug: skillsandagents-co-domain-security
source_filename: skillsandagents-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillsandagents.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 05:38:18 2027 GMT\n  hsts: false\n- host: app.skillsandagents.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:56:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: skillsandagents.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillsandagents-co/security/skillsandagents-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agent Skills
- Claude
- Plugins
- MCP
- Catalog
---
