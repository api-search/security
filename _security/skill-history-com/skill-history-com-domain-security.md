---
api_specs:
- filename: skill-history-com-chart-api-openapi.yml
  format: yaml
  label: skill-history.com Chart API
  slug: skill-history-com-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skill-history-com/openapi/skill-history-com-chart-api-openapi.yml
- filename: skill-history-com-skill-history-com-api-api-openapi.yml
  format: yaml
  label: skill-history.com Skill History.com API
  slug: skill-history-com-skill-history-com-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skill-history-com/openapi/skill-history-com-skill-history-com-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skill-history.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 19:32:05 2027 GMT
  host: skill-history.com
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
name: skill-history.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skill-history.com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: skill-history.com
provider_slug: skill-history-com
slug: skill-history-com-domain-security
source_filename: skill-history-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skill-history.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:32:05 2027 GMT\n  hsts: false\ndomains:\n- domain: skill-history.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skill-history-com/security/skill-history-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Agent Skills
- Analytics
- Claw Hub
- Download Statistics
- Badges
- Charts
- MCP
- Open Source
---
