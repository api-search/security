---
api_specs:
- filename: braigetori-com-discovery-api-openapi.yml
  format: yaml
  label: Braigetori Discovery API
  slug: braigetori-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-discovery-api-openapi.yml
- filename: braigetori-com-joining-api-openapi.yml
  format: yaml
  label: Braigetori Joining API
  slug: braigetori-com-joining-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-joining-api-openapi.yml
- filename: braigetori-com-me-api-openapi.yml
  format: yaml
  label: Braigetori Me API
  slug: braigetori-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-me-api-openapi.yml
- filename: braigetori-com-messages-api-openapi.yml
  format: yaml
  label: Braigetori Messages API
  slug: braigetori-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-messages-api-openapi.yml
- filename: braigetori-com-people-api-openapi.yml
  format: yaml
  label: Braigetori People API
  slug: braigetori-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-people-api-openapi.yml
- filename: braigetori-com-spaces-api-openapi.yml
  format: yaml
  label: Braigetori Spaces API
  slug: braigetori-com-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-spaces-api-openapi.yml
- filename: braigetori-com-teams-api-openapi.yml
  format: yaml
  label: Braigetori Teams API
  slug: braigetori-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-teams-api-openapi.yml
- filename: braigetori-com-threads-api-openapi.yml
  format: yaml
  label: Braigetori Threads API
  slug: braigetori-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-threads-api-openapi.yml
- filename: braigetori-com-work-api-openapi.yml
  format: yaml
  label: Braigetori Work API
  slug: braigetori-com-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/braigetori-com/openapi/braigetori-com-work-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: braigetori.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 17:23:47 2027 GMT
  host: braigetori.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Braigetori Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Braigetori, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Braigetori
provider_slug: braigetori-com
slug: braigetori-com-domain-security
source_filename: braigetori-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: braigetori.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:23:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: braigetori.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/braigetori-com/security/braigetori-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Collaboration
- Version Control
- Task Management
- MCP
- Agent Coordination
- Developer Tools
---
