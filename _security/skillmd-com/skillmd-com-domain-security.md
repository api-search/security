---
api_specs:
- filename: skillmd-com-health-api-openapi.yml
  format: yaml
  label: Skill.md Health API
  slug: skillmd-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillmd-com/openapi/skillmd-com-health-api-openapi.yml
- filename: skillmd-com-search-api-openapi.yml
  format: yaml
  label: Skill.md Search API
  slug: skillmd-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillmd-com/openapi/skillmd-com-search-api-openapi.yml
- filename: skillmd-com-skills-api-openapi.yml
  format: yaml
  label: Skill.md Skills API
  slug: skillmd-com-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillmd-com/openapi/skillmd-com-skills-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: skillmd.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 14:48:12 2027 GMT
  host: skillmd.com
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
- cert_expires: Jan 29 12:34:50 2027 GMT
  host: api.skillmd.com
  hsts: null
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
name: Skill.md Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skill.md, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Skill.md
provider_slug: skillmd-com
slug: skillmd-com-domain-security
source_filename: skillmd-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillmd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:48:12 2027 GMT\n  hsts: false\n- host: api.skillmd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:34:50 2027 GMT\n  hsts: null\ndomains:\n- domain: skillmd.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillmd-com/security/skillmd-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Agent Skills
- AI Agents
- Registry
- MCP
- Developer Tools
- Claude Code
---
