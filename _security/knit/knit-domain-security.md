---
api_specs:
- filename: knit-departments-api-openapi.yml
  format: yaml
  label: Knit Departments API
  slug: knit-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-departments-api-openapi.yml
- filename: knit-employees-api-openapi.yml
  format: yaml
  label: Knit Employees API
  slug: knit-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-employees-api-openapi.yml
- filename: knit-integrations-api-openapi.yml
  format: yaml
  label: Knit Integrations API
  slug: knit-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-integrations-api-openapi.yml
- filename: knit-jobs-api-openapi.yml
  format: yaml
  label: Knit Jobs API
  slug: knit-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-jobs-api-openapi.yml
- filename: knit-locations-api-openapi.yml
  format: yaml
  label: Knit Locations API
  slug: knit-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-locations-api-openapi.yml
- filename: knit-syncs-api-openapi.yml
  format: yaml
  label: Knit Syncs API
  slug: knit-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-syncs-api-openapi.yml
- filename: knit-time-off-api-openapi.yml
  format: yaml
  label: Knit Time Off API
  slug: knit-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-time-off-api-openapi.yml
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
  domain: getknit.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: www.getknit.dev
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 13:56:26 2027 GMT
  host: developers.getknit.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: api.getknit.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Knit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Knit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Knit
provider_slug: knit
slug: knit-domain-security
source_filename: knit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getknit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developers.getknit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:56:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getknit.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: getknit.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/knit/security/knit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- HR Integrations
- HRIS
- Unified API
- Integration Platform
- API Management
- iPaaS
- Automation
- SaaS Integration
- AI Agents
---
