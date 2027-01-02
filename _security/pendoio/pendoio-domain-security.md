---
api_specs:
- filename: pendoio-account-api-openapi.yml
  format: yaml
  label: Pendo.io Account API
  slug: pendoio-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-account-api-openapi.yml
- filename: pendoio-admin-api-openapi.yml
  format: yaml
  label: Pendo.io Admin API
  slug: pendoio-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-admin-api-openapi.yml
- filename: pendoio-aggregation-api-openapi.yml
  format: yaml
  label: Pendo.io Aggregation API
  slug: pendoio-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-aggregation-api-openapi.yml
- filename: pendoio-bulk-deletion-gdpr-ccpa-api-openapi.yml
  format: yaml
  label: Pendo.io Bulk Deletion (GDPR/CCPA) API
  slug: pendoio-bulk-deletion-gdpr-ccpa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-bulk-deletion-gdpr-ccpa-api-openapi.yml
- filename: pendoio-conversations-api-openapi.yml
  format: yaml
  label: Pendo.io Conversations API
  slug: pendoio-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-conversations-api-openapi.yml
- filename: pendoio-data-sync-api-openapi.yml
  format: yaml
  label: Pendo.io Data Sync API
  slug: pendoio-data-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-data-sync-api-openapi.yml
- filename: pendoio-exclude-lists-servers-api-openapi.yml
  format: yaml
  label: Pendo.io Exclude Lists & Servers API
  slug: pendoio-exclude-lists-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-exclude-lists-servers-api-openapi.yml
- filename: pendoio-feature-api-openapi.yml
  format: yaml
  label: Pendo.io Feature API
  slug: pendoio-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-feature-api-openapi.yml
- filename: pendoio-guide-api-openapi.yml
  format: yaml
  label: Pendo.io Guide API
  slug: pendoio-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-guide-api-openapi.yml
- filename: pendoio-listen-api-openapi.yml
  format: yaml
  label: Pendo.io Listen API
  slug: pendoio-listen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-listen-api-openapi.yml
- filename: pendoio-metadata-api-openapi.yml
  format: yaml
  label: Pendo.io Metadata API
  slug: pendoio-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-metadata-api-openapi.yml
- filename: pendoio-page-api-openapi.yml
  format: yaml
  label: Pendo.io Page API
  slug: pendoio-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-page-api-openapi.yml
- filename: pendoio-report-api-openapi.yml
  format: yaml
  label: Pendo.io Report API
  slug: pendoio-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-report-api-openapi.yml
- filename: pendoio-segment-api-openapi.yml
  format: yaml
  label: Pendo.io Segment API
  slug: pendoio-segment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-segment-api-openapi.yml
- filename: pendoio-track-api-openapi.yml
  format: yaml
  label: Pendo.io Track API
  slug: pendoio-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-track-api-openapi.yml
- filename: pendoio-visitor-api-openapi.yml
  format: yaml
  label: Pendo.io Visitor API
  slug: pendoio-visitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-visitor-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pendo.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - slack
hosts:
- cert_expires: Mar 14 12:42:39 2027 GMT
  host: www.pendo.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 23:49:34 2027 GMT
  host: engageapi.pendo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 30 23:59:59 2027 GMT
  host: app.pendo.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pendo.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pendo.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Pendo.io
provider_slug: pendoio
slug: pendoio-domain-security
source_filename: pendoio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pendo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 12:42:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: engageapi.pendo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:49:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.pendo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pendo.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pendoio/security/pendoio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Product Analytics
- Product Experience
- Digital Adoption
- User Analytics
- In-App Guidance
- Customer Feedback
- Software-as-a-Service
---
