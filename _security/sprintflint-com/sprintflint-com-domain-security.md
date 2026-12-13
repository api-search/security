---
api_specs:
- filename: sprintflint-com-openapi-generated.yml
  format: yaml
  label: SprintFlint API
  slug: sprintflint-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprintflint-com/openapi/_ae-authored/sprintflint-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sprintflint.com
  spf: true
hosts:
- cert_expires: Jan 27 20:08:28 2027 GMT
  host: sprintflint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SprintFlint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SprintFlint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SprintFlint
provider_slug: sprintflint-com
slug: sprintflint-com-domain-security
source_filename: sprintflint-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sprintflint.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 20:08:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sprintflint.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sprintflint-com/security/sprintflint-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agile
- Sprint Management
- Software-as-a-Service
- Project Management
---
