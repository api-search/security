---
api_specs:
- filename: codecombat-auth-api-openapi.yml
  format: yaml
  label: CodeCombat Auth API
  slug: codecombat-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecombat/openapi/codecombat-auth-api-openapi.yml
- filename: codecombat-clans-api-openapi.yml
  format: yaml
  label: CodeCombat Clans API
  slug: codecombat-clans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecombat/openapi/codecombat-clans-api-openapi.yml
- filename: codecombat-classrooms-api-openapi.yml
  format: yaml
  label: CodeCombat Classrooms API
  slug: codecombat-classrooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecombat/openapi/codecombat-classrooms-api-openapi.yml
- filename: codecombat-stats-api-openapi.yml
  format: yaml
  label: CodeCombat Stats API
  slug: codecombat-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecombat/openapi/codecombat-stats-api-openapi.yml
- filename: codecombat-users-api-openapi.yml
  format: yaml
  label: CodeCombat Users API
  slug: codecombat-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecombat/openapi/codecombat-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: codecombat.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 17:35:11 2027 GMT
  host: www.codecombat.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 17:35:11 2027 GMT
  host: api-docs.codecombat.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 17:35:11 2027 GMT
  host: codecombat.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CodeCombat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CodeCombat, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CodeCombat
provider_slug: codecombat
slug: codecombat-domain-security
source_filename: codecombat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.codecombat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:35:11 2027 GMT\n  hsts: false\n- host: api-docs.codecombat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:35:11 2027 GMT\n  hsts: false\n- host: codecombat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:35:11 2027 GMT\n  hsts: false\ndomains:\n- domain: codecombat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codecombat/security/codecombat-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Education
- EdTech
- Coding
- Learning
- Classroom
- Students
- Gamification
- SSO
- Developer Tools
---
