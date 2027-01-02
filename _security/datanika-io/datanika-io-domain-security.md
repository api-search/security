---
api_specs:
- filename: datanika-io-catalog-api-openapi.yml
  format: yaml
  label: Datanika Catalog API
  slug: datanika-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-catalog-api-openapi.yml
- filename: datanika-io-connections-api-openapi.yml
  format: yaml
  label: Datanika Connections API
  slug: datanika-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-connections-api-openapi.yml
- filename: datanika-io-import-api-openapi.yml
  format: yaml
  label: Datanika Import API
  slug: datanika-io-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-import-api-openapi.yml
- filename: datanika-io-notifications-api-openapi.yml
  format: yaml
  label: Datanika Notifications API
  slug: datanika-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-notifications-api-openapi.yml
- filename: datanika-io-pipelines-api-openapi.yml
  format: yaml
  label: Datanika Pipelines API
  slug: datanika-io-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-pipelines-api-openapi.yml
- filename: datanika-io-runs-api-openapi.yml
  format: yaml
  label: Datanika Runs API
  slug: datanika-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-runs-api-openapi.yml
- filename: datanika-io-schedules-api-openapi.yml
  format: yaml
  label: Datanika Schedules API
  slug: datanika-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-schedules-api-openapi.yml
- filename: datanika-io-transformations-api-openapi.yml
  format: yaml
  label: Datanika Transformations API
  slug: datanika-io-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-transformations-api-openapi.yml
- filename: datanika-io-uploads-api-openapi.yml
  format: yaml
  label: Datanika Uploads API
  slug: datanika-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: datanika.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 17:07:26 2027 GMT
  host: datanika.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Datanika Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datanika, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Datanika
provider_slug: datanika-io
slug: datanika-io-domain-security
source_filename: datanika-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datanika.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:07:26 2027 GMT\n  hsts: false\ndomains:\n- domain: datanika.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datanika-io/security/datanika-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data Pipeline
- ELT
- dbt
- Data Integration
- Open Source
- MCP
- AI Agents
---
