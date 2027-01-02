---
api_specs:
- filename: workingmachines-dev-actions-api-openapi.yml
  format: yaml
  label: Working Machines Actions API
  slug: workingmachines-dev-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-actions-api-openapi.yml
- filename: workingmachines-dev-catalog-api-openapi.yml
  format: yaml
  label: Working Machines Catalog API
  slug: workingmachines-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-catalog-api-openapi.yml
- filename: workingmachines-dev-health-api-openapi.yml
  format: yaml
  label: Working Machines Health API
  slug: workingmachines-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-health-api-openapi.yml
- filename: workingmachines-dev-mcp-api-openapi.yml
  format: yaml
  label: Working Machines MCP API
  slug: workingmachines-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workingmachines.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 20:36:18 2027 GMT
  host: workingmachines.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 20:36:18 2027 GMT
  host: www.workingmachines.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 19:10:20 2027 GMT
  host: app.workingmachines.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Working Machines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Working Machines, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Working Machines
provider_slug: workingmachines-dev
slug: workingmachines-dev-domain-security
source_filename: workingmachines-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workingmachines.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:36:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.workingmachines.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:36:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.workingmachines.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:10:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: workingmachines.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workingmachines-dev/security/workingmachines-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Integration
- Platform
- Agents
- Automation
- Company
---
