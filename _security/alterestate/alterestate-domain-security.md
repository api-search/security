---
api_specs:
- filename: alterestate-agents-api-openapi.yml
  format: yaml
  label: AlterEstate Agents API
  slug: alterestate-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-agents-api-openapi.yml
- filename: alterestate-developments-api-openapi.yml
  format: yaml
  label: AlterEstate Developments API
  slug: alterestate-developments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-developments-api-openapi.yml
- filename: alterestate-leads-api-openapi.yml
  format: yaml
  label: AlterEstate Leads API
  slug: alterestate-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-leads-api-openapi.yml
- filename: alterestate-locations-api-openapi.yml
  format: yaml
  label: AlterEstate Locations API
  slug: alterestate-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-locations-api-openapi.yml
- filename: alterestate-properties-api-openapi.yml
  format: yaml
  label: AlterEstate Properties API
  slug: alterestate-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-properties-api-openapi.yml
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
  domain: alterestate.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Jan 21 22:12:18 2027 GMT
  host: alterestate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 22:01:41 2027 GMT
  host: dev.alterestate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 00:15:54 2027 GMT
  host: secure.alterestate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AlterEstate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AlterEstate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AlterEstate
provider_slug: alterestate
slug: alterestate-domain-security
source_filename: alterestate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alterestate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:12:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.alterestate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 22:01:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: secure.alterestate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 00:15:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: alterestate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - facebook\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alterestate/security/alterestate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Real Estate
- CRM
- Property Management
- Lead Management
- Latin America
- Software-as-a-Service
- Artificial Intelligence
- MCP
---
