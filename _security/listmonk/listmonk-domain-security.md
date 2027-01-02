---
api_specs:
- filename: listmonk-bounces-api-openapi.yml
  format: yaml
  label: listmonk Bounces API
  slug: listmonk-bounces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-bounces-api-openapi.yml
- filename: listmonk-campaigns-api-openapi.yml
  format: yaml
  label: listmonk Campaigns API
  slug: listmonk-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-campaigns-api-openapi.yml
- filename: listmonk-import-api-openapi.yml
  format: yaml
  label: listmonk Import API
  slug: listmonk-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-import-api-openapi.yml
- filename: listmonk-lists-api-openapi.yml
  format: yaml
  label: listmonk Lists API
  slug: listmonk-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-lists-api-openapi.yml
- filename: listmonk-media-api-openapi.yml
  format: yaml
  label: listmonk Media API
  slug: listmonk-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-media-api-openapi.yml
- filename: listmonk-subscribers-api-openapi.yml
  format: yaml
  label: listmonk Subscribers API
  slug: listmonk-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-subscribers-api-openapi.yml
- filename: listmonk-templates-api-openapi.yml
  format: yaml
  label: listmonk Templates API
  slug: listmonk-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-templates-api-openapi.yml
- filename: listmonk-transactional-api-openapi.yml
  format: yaml
  label: listmonk Transactional API
  slug: listmonk-transactional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-transactional-api-openapi.yml
- filename: listmonk-admin-api-openapi.yml
  format: yaml
  label: listmonk Admin API
  slug: listmonk-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-admin-api-openapi.yml
- filename: listmonk-logs-api-openapi.yml
  format: yaml
  label: listmonk Logs API
  slug: listmonk-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-logs-api-openapi.yml
- filename: listmonk-maintenance-api-openapi.yml
  format: yaml
  label: listmonk Maintenance API
  slug: listmonk-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-maintenance-api-openapi.yml
- filename: listmonk-miscellaneous-api-openapi.yml
  format: yaml
  label: listmonk Miscellaneous API
  slug: listmonk-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-miscellaneous-api-openapi.yml
- filename: listmonk-public-api-openapi.yml
  format: yaml
  label: listmonk Public API
  slug: listmonk-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-public-api-openapi.yml
- filename: listmonk-settings-api-openapi.yml
  format: yaml
  label: listmonk Settings API
  slug: listmonk-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listmonk/openapi/listmonk-settings-api-openapi.yml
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
  domain: listmonk.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 17:57:49 2027 GMT
  host: listmonk.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: listmonk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for listmonk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: listmonk
provider_slug: listmonk
slug: listmonk-domain-security
source_filename: listmonk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: listmonk.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:57:49 2027 GMT\n  hsts: false\ndomains:\n- domain: listmonk.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/listmonk/security/listmonk-domain-security.yml
summary_line: TLSv1.3
tags:
- Email
- Newsletters
- Mailing List
- Marketing
- Transactional Email
- Campaigns
- Subscribers
- Bounce Handling
- Open Source
- Self-Hosted
- Go
- PostgreSQL
---
