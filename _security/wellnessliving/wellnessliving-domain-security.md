---
api_specs:
- filename: wellnessliving-appointments-api-openapi.yml
  format: yaml
  label: WellnessLiving Appointments API
  slug: wellnessliving-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-appointments-api-openapi.yml
- filename: wellnessliving-authentication-api-openapi.yml
  format: yaml
  label: WellnessLiving Authentication API
  slug: wellnessliving-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-authentication-api-openapi.yml
- filename: wellnessliving-booking-api-openapi.yml
  format: yaml
  label: WellnessLiving Booking API
  slug: wellnessliving-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-booking-api-openapi.yml
- filename: wellnessliving-business-api-openapi.yml
  format: yaml
  label: WellnessLiving Business API
  slug: wellnessliving-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-business-api-openapi.yml
- filename: wellnessliving-catalog-api-openapi.yml
  format: yaml
  label: WellnessLiving Catalog API
  slug: wellnessliving-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-catalog-api-openapi.yml
- filename: wellnessliving-classes-api-openapi.yml
  format: yaml
  label: WellnessLiving Classes API
  slug: wellnessliving-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-classes-api-openapi.yml
- filename: wellnessliving-clients-api-openapi.yml
  format: yaml
  label: WellnessLiving Clients API
  slug: wellnessliving-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-clients-api-openapi.yml
- filename: wellnessliving-locations-api-openapi.yml
  format: yaml
  label: WellnessLiving Locations API
  slug: wellnessliving-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-locations-api-openapi.yml
- filename: wellnessliving-payments-api-openapi.yml
  format: yaml
  label: WellnessLiving Payments API
  slug: wellnessliving-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-payments-api-openapi.yml
- filename: wellnessliving-promotions-api-openapi.yml
  format: yaml
  label: WellnessLiving Promotions API
  slug: wellnessliving-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-promotions-api-openapi.yml
- filename: wellnessliving-reports-api-openapi.yml
  format: yaml
  label: WellnessLiving Reports API
  slug: wellnessliving-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-reports-api-openapi.yml
- filename: wellnessliving-reviews-api-openapi.yml
  format: yaml
  label: WellnessLiving Reviews API
  slug: wellnessliving-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-reviews-api-openapi.yml
- filename: wellnessliving-rewards-api-openapi.yml
  format: yaml
  label: WellnessLiving Rewards API
  slug: wellnessliving-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-rewards-api-openapi.yml
- filename: wellnessliving-staff-api-openapi.yml
  format: yaml
  label: WellnessLiving Staff API
  slug: wellnessliving-staff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-staff-api-openapi.yml
- filename: wellnessliving-websocket-api-openapi.yml
  format: yaml
  label: WellnessLiving WebSocket API
  slug: wellnessliving-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellnessliving/openapi/wellnessliving-websocket-api-openapi.yml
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
  domain: wellnessliving.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - globalsign
  - google
  - miro
  - openai
hosts:
- cert_expires: Feb 27 06:49:55 2027 GMT
  host: www.wellnessliving.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  4 10:36:30 2027 GMT
  host: help.wellnessliving.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 06:49:55 2027 GMT
  host: us.wellnessliving.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WellnessLiving Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WellnessLiving, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WellnessLiving
provider_slug: wellnessliving
slug: wellnessliving-domain-security
source_filename: wellnessliving-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wellnessliving.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 06:49:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.wellnessliving.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 10:36:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us.wellnessliving.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 06:49:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wellnessliving.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - globalsign\n  - google\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wellnessliving/security/wellnessliving-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Wellness
- Spa
- Business Management
- Scheduling
- Membership
- Point-of-Sale
- Real-Time
---
