---
api_specs:
- filename: movemate-app-health-api-openapi.yml
  format: yaml
  label: MoveMate Health API
  slug: movemate-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movemate-app/openapi/movemate-app-health-api-openapi.yml
- filename: movemate-app-mcp-api-openapi.yml
  format: yaml
  label: MoveMate MCP API
  slug: movemate-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movemate-app/openapi/movemate-app-mcp-api-openapi.yml
- filename: movemate-app-oauth-api-openapi.yml
  format: yaml
  label: MoveMate OAuth API
  slug: movemate-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movemate-app/openapi/movemate-app-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - shboj62d.up.railway.app.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: movemate.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 05:09:26 2027 GMT
  host: movemate.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 14:56:16 2027 GMT
  host: api.movemate.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MoveMate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MoveMate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MoveMate
provider_slug: movemate-app
slug: movemate-app-domain-security
source_filename: movemate-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: movemate.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 05:09:26 2027 GMT\n  hsts: false\n- host: api.movemate.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:56:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: movemate.app\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - shboj62d.up.railway.app.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/movemate-app/security/movemate-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fitness
- Artificial Intelligence
- Workouts
- Health
- Mobile
---
