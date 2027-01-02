---
api_specs:
- filename: joinways-app-analytics-api-openapi.yml
  format: yaml
  label: Joinways Analytics API
  slug: joinways-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-analytics-api-openapi.yml
- filename: joinways-app-catalog-api-openapi.yml
  format: yaml
  label: Joinways Catalog API
  slug: joinways-app-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-catalog-api-openapi.yml
- filename: joinways-app-companies-api-openapi.yml
  format: yaml
  label: Joinways Companies API
  slug: joinways-app-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-companies-api-openapi.yml
- filename: joinways-app-events-api-openapi.yml
  format: yaml
  label: Joinways Events API
  slug: joinways-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-events-api-openapi.yml
- filename: joinways-app-invoices-api-openapi.yml
  format: yaml
  label: Joinways Invoices API
  slug: joinways-app-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-invoices-api-openapi.yml
- filename: joinways-app-leads-api-openapi.yml
  format: yaml
  label: Joinways Leads API
  slug: joinways-app-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-leads-api-openapi.yml
- filename: joinways-app-notifications-api-openapi.yml
  format: yaml
  label: Joinways Notifications API
  slug: joinways-app-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-notifications-api-openapi.yml
- filename: joinways-app-people-api-openapi.yml
  format: yaml
  label: Joinways People API
  slug: joinways-app-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-people-api-openapi.yml
- filename: joinways-app-quotes-api-openapi.yml
  format: yaml
  label: Joinways Quotes API
  slug: joinways-app-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-quotes-api-openapi.yml
- filename: joinways-app-search-api-openapi.yml
  format: yaml
  label: Joinways Search API
  slug: joinways-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-search-api-openapi.yml
- filename: joinways-app-tasks-api-openapi.yml
  format: yaml
  label: Joinways Tasks API
  slug: joinways-app-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-tasks-api-openapi.yml
- filename: joinways-app-team-api-openapi.yml
  format: yaml
  label: Joinways Team API
  slug: joinways-app-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-team-api-openapi.yml
- filename: joinways-app-venues-api-openapi.yml
  format: yaml
  label: Joinways Venues API
  slug: joinways-app-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-venues-api-openapi.yml
- filename: joinways-app-webhooks-api-openapi.yml
  format: yaml
  label: Joinways Webhooks API
  slug: joinways-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinways-app/openapi/joinways-app-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: mcp.joinways.app
    published: true
  dnssec: true
  dnssec_validated: true
  domain: joinways.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 07:45:09 2027 GMT
  host: joinways.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Joinways Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Joinways, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Joinways
provider_slug: joinways-app
slug: joinways-app-domain-security
source_filename: joinways-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: joinways.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:45:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: joinways.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.joinways.app\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/joinways-app/security/joinways-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Event Management
- Software-as-a-Service
- CRM
- Venue Software
- Multilingual
---
