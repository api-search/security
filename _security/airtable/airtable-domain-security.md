---
api_specs:
- filename: airtable-bases-api-openapi.yml
  format: yaml
  label: Airtable Bases API
  slug: airtable-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtable/openapi/airtable-bases-api-openapi.yml
- filename: airtable-comments-api-openapi.yml
  format: yaml
  label: Airtable Comments API
  slug: airtable-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtable/openapi/airtable-comments-api-openapi.yml
- filename: airtable-fields-api-openapi.yml
  format: yaml
  label: Airtable Fields API
  slug: airtable-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtable/openapi/airtable-fields-api-openapi.yml
- filename: airtable-groups-api-openapi.yml
  format: yaml
  label: Airtable Groups API
  slug: airtable-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtable/openapi/airtable-groups-api-openapi.yml
- filename: airtable-records-api-openapi.yml
  format: yaml
  label: Airtable Records API
  slug: airtable-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtable/openapi/airtable-records-api-openapi.yml
- filename: airtable-tables-api-openapi.yml
  format: yaml
  label: Airtable Tables API
  slug: airtable-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtable/openapi/airtable-tables-api-openapi.yml
- filename: airtable-users-api-openapi.yml
  format: yaml
  label: Airtable Users API
  slug: airtable-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtable/openapi/airtable-users-api-openapi.yml
- filename: airtable-webhooks-api-openapi.yml
  format: yaml
  label: Airtable Webhooks API
  slug: airtable-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airtable/openapi/airtable-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: airtable.com
  spf: true
hosts:
- cert_expires: May 26 03:23:50 2027 GMT
  host: www.airtable.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 23:59:59 2027 GMT
  host: airtable.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: May  3 23:59:59 2027 GMT
  host: api.airtable.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Airtable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airtable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Airtable
provider_slug: airtable
slug: airtable-domain-security
source_filename: airtable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airtable.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 03:23:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: airtable.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.airtable.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: airtable.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airtable/security/airtable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Application
- Collaboration
- Data
- Database
- Low-Code
- Productivity
- Spreadsheets
---
