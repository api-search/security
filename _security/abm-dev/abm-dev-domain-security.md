---
api_specs:
- filename: abm-dev-campaigns-api-openapi.yml
  format: yaml
  label: abm-dev Campaigns API
  slug: abm-dev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-campaigns-api-openapi.yml
- filename: abm-dev-crm-api-openapi.yml
  format: yaml
  label: abm-dev CRM API
  slug: abm-dev-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-crm-api-openapi.yml
- filename: abm-dev-enrichment-api-openapi.yml
  format: yaml
  label: abm-dev Enrichment API
  slug: abm-dev-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-enrichment-api-openapi.yml
- filename: abm-dev-enrichment-config-api-openapi.yml
  format: yaml
  label: abm-dev Enrichment Config API
  slug: abm-dev-enrichment-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-enrichment-config-api-openapi.yml
- filename: abm-dev-field-configuration-api-openapi.yml
  format: yaml
  label: abm-dev Field Configuration API
  slug: abm-dev-field-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-field-configuration-api-openapi.yml
- filename: abm-dev-health-api-openapi.yml
  format: yaml
  label: abm-dev Health API
  slug: abm-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-health-api-openapi.yml
- filename: abm-dev-organization-api-openapi.yml
  format: yaml
  label: abm-dev Organization API
  slug: abm-dev-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-organization-api-openapi.yml
- filename: abm-dev-people-finder-api-openapi.yml
  format: yaml
  label: abm-dev People Finder API
  slug: abm-dev-people-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-people-finder-api-openapi.yml
- filename: abm-dev-webhooks-api-openapi.yml
  format: yaml
  label: abm-dev Webhooks API
  slug: abm-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abm-dev/openapi/abm-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abm.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 10:36:16 2027 GMT
  host: abm.dev
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 21 10:36:16 2027 GMT
  host: api.abm.dev
  hsts: null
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
- host: api-dev.abm.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: abm-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for abm-dev, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: abm-dev
provider_slug: abm-dev
slug: abm-dev-domain-security
source_filename: abm-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abm.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:36:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.abm.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:36:16 2027 GMT\n  hsts: null\n- host: api-dev.abm.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: abm.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/abm-dev/security/abm-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Account Based Marketing
- AI Agents
- Data Enrichment
- B2B
- Marketing API
---
