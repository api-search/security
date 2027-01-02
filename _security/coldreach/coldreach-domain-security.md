---
api_specs:
- filename: coldreach-accounts-api-openapi.yml
  format: yaml
  label: Coldreach Accounts API
  slug: coldreach-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-accounts-api-openapi.yml
- filename: coldreach-analytics-api-openapi.yml
  format: yaml
  label: Coldreach Analytics API
  slug: coldreach-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-analytics-api-openapi.yml
- filename: coldreach-assignments-api-openapi.yml
  format: yaml
  label: Coldreach Assignments API
  slug: coldreach-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-assignments-api-openapi.yml
- filename: coldreach-authentication-api-openapi.yml
  format: yaml
  label: Coldreach Authentication API
  slug: coldreach-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-authentication-api-openapi.yml
- filename: coldreach-campaigns-api-openapi.yml
  format: yaml
  label: Coldreach Campaigns API
  slug: coldreach-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-campaigns-api-openapi.yml
- filename: coldreach-jobs-api-openapi.yml
  format: yaml
  label: Coldreach Jobs API
  slug: coldreach-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-jobs-api-openapi.yml
- filename: coldreach-raw-operations-api-openapi.yml
  format: yaml
  label: Coldreach Raw Operations API
  slug: coldreach-raw-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-raw-operations-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: coldreach.ai
  spf: true
hosts:
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: coldreach.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Coldreach Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coldreach, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Coldreach
provider_slug: coldreach
slug: coldreach-domain-security
source_filename: coldreach-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coldreach.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: coldreach.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coldreach/security/coldreach-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Sales
- Lead Generation
- Outbound
---
