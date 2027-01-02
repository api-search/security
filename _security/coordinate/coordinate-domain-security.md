---
api_specs:
- filename: coordinate-comments-api-openapi.yml
  format: yaml
  label: Coordinate Comments API
  slug: coordinate-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-comments-api-openapi.yml
- filename: coordinate-entity-api-openapi.yml
  format: yaml
  label: Coordinate Entity API
  slug: coordinate-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-entity-api-openapi.yml
- filename: coordinate-goals-api-openapi.yml
  format: yaml
  label: Coordinate Goals API
  slug: coordinate-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-goals-api-openapi.yml
- filename: coordinate-groups-api-openapi.yml
  format: yaml
  label: Coordinate Groups API
  slug: coordinate-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-groups-api-openapi.yml
- filename: coordinate-organizations-api-openapi.yml
  format: yaml
  label: Coordinate Organizations API
  slug: coordinate-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-organizations-api-openapi.yml
- filename: coordinate-progress-reports-api-openapi.yml
  format: yaml
  label: Coordinate Progress Reports API
  slug: coordinate-progress-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-progress-reports-api-openapi.yml
- filename: coordinate-project-pages-api-openapi.yml
  format: yaml
  label: Coordinate Project Pages API
  slug: coordinate-project-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-project-pages-api-openapi.yml
- filename: coordinate-projects-api-openapi.yml
  format: yaml
  label: Coordinate Projects API
  slug: coordinate-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-projects-api-openapi.yml
- filename: coordinate-stakeholders-api-openapi.yml
  format: yaml
  label: Coordinate Stakeholders API
  slug: coordinate-stakeholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-stakeholders-api-openapi.yml
- filename: coordinate-storage-api-openapi.yml
  format: yaml
  label: Coordinate Storage API
  slug: coordinate-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-storage-api-openapi.yml
- filename: coordinate-tasks-api-openapi.yml
  format: yaml
  label: Coordinate Tasks API
  slug: coordinate-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-tasks-api-openapi.yml
- filename: coordinate-users-api-openapi.yml
  format: yaml
  label: Coordinate Users API
  slug: coordinate-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-users-api-openapi.yml
- filename: coordinate-webhooks-api-openapi.yml
  format: yaml
  label: Coordinate Webhooks API
  slug: coordinate-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-webhooks-api-openapi.yml
- filename: coordinate-coordinate-rest-api-api-openapi.yml
  format: yaml
  label: Coordinate REST API
  slug: coordinate-coordinate-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coordinate/openapi/coordinate-coordinate-rest-api-api-openapi.yml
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
  domain: coordinatehq.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 10:46:52 2027 GMT
  host: coordinatehq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: app.coordinatehq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Coordinate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coordinate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Coordinate
provider_slug: coordinate
slug: coordinate-domain-security
source_filename: coordinate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coordinatehq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:46:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.coordinatehq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: coordinatehq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coordinate/security/coordinate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise Saas
- Project Management
- Client Portal
- Client Onboarding
- Professional Services
- Workflow Automation
- Collaboration
- Webhook
---
