---
api_specs:
- filename: skillssafe-com-meta-api-openapi.yml
  format: yaml
  label: SkillsSafe Meta API
  slug: skillssafe-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillssafe-com/openapi/skillssafe-com-meta-api-openapi.yml
- filename: skillssafe-com-reports-api-openapi.yml
  format: yaml
  label: SkillsSafe Reports API
  slug: skillssafe-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillssafe-com/openapi/skillssafe-com-reports-api-openapi.yml
- filename: skillssafe-com-scanning-api-openapi.yml
  format: yaml
  label: SkillsSafe Scanning API
  slug: skillssafe-com-scanning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillssafe-com/openapi/skillssafe-com-scanning-api-openapi.yml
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
  domain: skillssafe.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 09:06:42 2027 GMT
  host: skillssafe.com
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
name: SkillsSafe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SkillsSafe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SkillsSafe
provider_slug: skillssafe-com
slug: skillssafe-com-domain-security
source_filename: skillssafe-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillssafe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:06:42 2027 GMT\n  hsts: false\ndomains:\n- domain: skillssafe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillssafe-com/security/skillssafe-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- Security
- Agent Skills
- MCP
- Prompt Injection
- Scanning
---
