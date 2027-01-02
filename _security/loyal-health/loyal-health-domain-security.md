---
api_specs:
- filename: loyal-health-analytics-api-openapi.yml
  format: yaml
  label: Loyal Health Analytics API
  slug: loyal-health-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-analytics-api-openapi.yml
- filename: loyal-health-archived-conversations-api-openapi.yml
  format: yaml
  label: Loyal Health Archived Conversations API
  slug: loyal-health-archived-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-archived-conversations-api-openapi.yml
- filename: loyal-health-client-search-api-openapi.yml
  format: yaml
  label: Loyal Health Client  Search API
  slug: loyal-health-client-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-client-search-api-openapi.yml
- filename: loyal-health-comments-api-openapi.yml
  format: yaml
  label: Loyal Health Comments API
  slug: loyal-health-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-comments-api-openapi.yml
- filename: loyal-health-custom-field-definition-api-openapi.yml
  format: yaml
  label: Loyal Health Custom Field Definition API
  slug: loyal-health-custom-field-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-custom-field-definition-api-openapi.yml
- filename: loyal-health-entity-search-api-openapi.yml
  format: yaml
  label: Loyal Health Entity  Search API
  slug: loyal-health-entity-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-entity-search-api-openapi.yml
- filename: loyal-health-form-fills-api-openapi.yml
  format: yaml
  label: Loyal Health Form Fills API
  slug: loyal-health-form-fills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-form-fills-api-openapi.yml
- filename: loyal-health-location-api-openapi.yml
  format: yaml
  label: Loyal Health Location API
  slug: loyal-health-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-location-api-openapi.yml
- filename: loyal-health-locations-api-openapi.yml
  format: yaml
  label: Loyal Health Locations API
  slug: loyal-health-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-locations-api-openapi.yml
- filename: loyal-health-patient-surveys-api-openapi.yml
  format: yaml
  label: Loyal Health Patient Surveys API
  slug: loyal-health-patient-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-patient-surveys-api-openapi.yml
- filename: loyal-health-provider-api-openapi.yml
  format: yaml
  label: Loyal Health Provider API
  slug: loyal-health-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-provider-api-openapi.yml
- filename: loyal-health-providers-api-openapi.yml
  format: yaml
  label: Loyal Health Providers API
  slug: loyal-health-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-providers-api-openapi.yml
- filename: loyal-health-queues-api-openapi.yml
  format: yaml
  label: Loyal Health Queues API
  slug: loyal-health-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-queues-api-openapi.yml
- filename: loyal-health-rollups-api-openapi.yml
  format: yaml
  label: Loyal Health Rollups API
  slug: loyal-health-rollups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-rollups-api-openapi.yml
- filename: loyal-health-warmup-api-openapi.yml
  format: yaml
  label: Loyal Health Warmup API
  slug: loyal-health-warmup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyal-health/openapi/loyal-health-warmup-api-openapi.yml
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
  domain: loyalhealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  9 05:51:45 2027 GMT
  host: loyalhealth.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 17:10:50 2027 GMT
  host: hub.loyalhealth.com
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
- cert_expires: Feb 28 22:14:18 2027 GMT
  host: api.loyalhealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Loyal Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loyal Health, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Loyal Health
provider_slug: loyal-health
slug: loyal-health-domain-security
source_filename: loyal-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loyalhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:51:45 2027 GMT\n  hsts: false\n- host: hub.loyalhealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:10:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.loyalhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 22:14:18 2027 GMT\n  hsts: null\ndomains:\n- domain: loyalhealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loyal-health/security/loyal-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Patient Engagement
- Digital Platform
- Data Management
- Scheduling
---
