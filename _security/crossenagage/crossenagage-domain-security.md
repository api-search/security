---
api_specs:
- filename: crossenagage-event-management-api-openapi.yml
  format: yaml
  label: CrossEngage Event management API
  slug: crossenagage-event-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-event-management-api-openapi.yml
- filename: crossenagage-lead-management-api-openapi.yml
  format: yaml
  label: CrossEngage Lead management API
  slug: crossenagage-lead-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-lead-management-api-openapi.yml
- filename: crossenagage-opt-out-management-api-openapi.yml
  format: yaml
  label: CrossEngage Opt-out management API
  slug: crossenagage-opt-out-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-opt-out-management-api-openapi.yml
- filename: crossenagage-product-feed-api-openapi.yml
  format: yaml
  label: CrossEngage Product Feed API
  slug: crossenagage-product-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-product-feed-api-openapi.yml
- filename: crossenagage-user-attribute-management-api-openapi.yml
  format: yaml
  label: CrossEngage User Attribute Management API
  slug: crossenagage-user-attribute-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-user-attribute-management-api-openapi.yml
- filename: crossenagage-user-profile-management-api-openapi.yml
  format: yaml
  label: CrossEngage User profile management API
  slug: crossenagage-user-profile-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-user-profile-management-api-openapi.yml
- filename: crossenagage-destination-api-openapi.yml
  format: yaml
  label: CrossEngage Destination API
  slug: crossenagage-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-destination-api-openapi.yml
- filename: crossenagage-detailed-api-openapi.yml
  format: yaml
  label: CrossEngage Detailed API
  slug: crossenagage-detailed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-detailed-api-openapi.yml
- filename: crossenagage-event-class-api-openapi.yml
  format: yaml
  label: CrossEngage Event Class API
  slug: crossenagage-event-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-event-class-api-openapi.yml
- filename: crossenagage-export-api-openapi.yml
  format: yaml
  label: CrossEngage Export API
  slug: crossenagage-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-export-api-openapi.yml
- filename: crossenagage-files-api-openapi.yml
  format: yaml
  label: CrossEngage Files API
  slug: crossenagage-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-files-api-openapi.yml
- filename: crossenagage-kpi-api-openapi.yml
  format: yaml
  label: CrossEngage Kpi API
  slug: crossenagage-kpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-kpi-api-openapi.yml
- filename: crossenagage-overall-api-openapi.yml
  format: yaml
  label: CrossEngage Overall API
  slug: crossenagage-overall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossenagage/openapi/crossenagage-overall-api-openapi.yml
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
  domain: apiary.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crossengage.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: usermanagementv2.docs.apiary.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 30 23:59:59 2026 GMT
  host: api.crossengage.io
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
name: CrossEngage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CrossEngage, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CrossEngage
provider_slug: crossenagage
slug: crossenagage-domain-security
source_filename: crossenagage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usermanagementv2.docs.apiary.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: api.crossengage.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apiary.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: crossengage.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crossenagage/security/crossenagage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Customer Data Platform
- Marketing
- Customer Engagement
- Marketing Automation
- Cross-Channel
- Personalization
- Predictive Analytics
- Segmentation
- Campaign Management
- Product Feeds
- Data Export
- Webhook
- Web Tracking
- Germany
---
