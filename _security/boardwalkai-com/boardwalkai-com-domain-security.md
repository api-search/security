---
api_specs:
- filename: boardwalkai-com-account-api-openapi.yml
  format: yaml
  label: Boardwalk Account API
  slug: boardwalkai-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-account-api-openapi.yml
- filename: boardwalkai-com-alerts-api-openapi.yml
  format: yaml
  label: Boardwalk Alerts API
  slug: boardwalkai-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-alerts-api-openapi.yml
- filename: boardwalkai-com-analytics-api-openapi.yml
  format: yaml
  label: Boardwalk Analytics API
  slug: boardwalkai-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-analytics-api-openapi.yml
- filename: boardwalkai-com-documents-api-openapi.yml
  format: yaml
  label: Boardwalk Documents API
  slug: boardwalkai-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-documents-api-openapi.yml
- filename: boardwalkai-com-enrichment-api-openapi.yml
  format: yaml
  label: Boardwalk Enrichment API
  slug: boardwalkai-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-enrichment-api-openapi.yml
- filename: boardwalkai-com-exports-api-openapi.yml
  format: yaml
  label: Boardwalk Exports API
  slug: boardwalkai-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-exports-api-openapi.yml
- filename: boardwalkai-com-lists-api-openapi.yml
  format: yaml
  label: Boardwalk Lists API
  slug: boardwalkai-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-lists-api-openapi.yml
- filename: boardwalkai-com-locations-api-openapi.yml
  format: yaml
  label: Boardwalk Locations API
  slug: boardwalkai-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-locations-api-openapi.yml
- filename: boardwalkai-com-project-types-api-openapi.yml
  format: yaml
  label: Boardwalk Project types API
  slug: boardwalkai-com-project-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-project-types-api-openapi.yml
- filename: boardwalkai-com-projects-api-openapi.yml
  format: yaml
  label: Boardwalk Projects API
  slug: boardwalkai-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-projects-api-openapi.yml
- filename: boardwalkai-com-reference-api-openapi.yml
  format: yaml
  label: Boardwalk Reference API
  slug: boardwalkai-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardwalkai-com/openapi/boardwalkai-com-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boardwalkai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: boardwalkai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.boardwalkai.com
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
name: Boardwalk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boardwalk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Boardwalk
provider_slug: boardwalkai-com
slug: boardwalkai-com-domain-security
source_filename: boardwalkai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boardwalkai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.boardwalkai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: boardwalkai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boardwalkai-com/security/boardwalkai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Construction
- Data Platform
- Mapping
- Analytics
---
