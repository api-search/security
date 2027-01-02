---
api_specs:
- filename: navigate-access-codes-api-openapi.yml
  format: yaml
  label: Navigate Access codes API
  slug: navigate-access-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-access-codes-api-openapi.yml
- filename: navigate-assets-api-openapi.yml
  format: yaml
  label: Navigate Assets API
  slug: navigate-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-assets-api-openapi.yml
- filename: navigate-lennar-api-openapi.yml
  format: yaml
  label: Navigate Lennar API
  slug: navigate-lennar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-lennar-api-openapi.yml
- filename: navigate-line-items-api-openapi.yml
  format: yaml
  label: Navigate Line items API
  slug: navigate-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-line-items-api-openapi.yml
- filename: navigate-locations-api-openapi.yml
  format: yaml
  label: Navigate Locations API
  slug: navigate-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-locations-api-openapi.yml
- filename: navigate-markets-api-openapi.yml
  format: yaml
  label: Navigate Markets API
  slug: navigate-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-markets-api-openapi.yml
- filename: navigate-rejection-reason-options-api-openapi.yml
  format: yaml
  label: Navigate Rejection reason options API
  slug: navigate-rejection-reason-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-rejection-reason-options-api-openapi.yml
- filename: navigate-room-types-api-openapi.yml
  format: yaml
  label: Navigate Room types API
  slug: navigate-room-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-room-types-api-openapi.yml
- filename: navigate-rooms-api-openapi.yml
  format: yaml
  label: Navigate Rooms API
  slug: navigate-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-rooms-api-openapi.yml
- filename: navigate-scopes-api-openapi.yml
  format: yaml
  label: Navigate Scopes API
  slug: navigate-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-scopes-api-openapi.yml
- filename: navigate-scoping-api-openapi.yml
  format: yaml
  label: Navigate Scoping API
  slug: navigate-scoping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-scoping-api-openapi.yml
- filename: navigate-vendors-api-openapi.yml
  format: yaml
  label: Navigate Vendors API
  slug: navigate-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-vendors-api-openapi.yml
- filename: navigate-video-upload-requests-api-openapi.yml
  format: yaml
  label: Navigate Video Upload Requests API
  slug: navigate-video-upload-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-video-upload-requests-api-openapi.yml
- filename: navigate-visit-types-api-openapi.yml
  format: yaml
  label: Navigate Visit types API
  slug: navigate-visit-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-visit-types-api-openapi.yml
- filename: navigate-visits-api-openapi.yml
  format: yaml
  label: Navigate Visits API
  slug: navigate-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-visits-api-openapi.yml
- filename: navigate-work-orders-api-openapi.yml
  format: yaml
  label: Navigate Work orders API
  slug: navigate-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigate/openapi/navigate-work-orders-api-openapi.yml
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
  domain: navigate.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: navigateai.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 12:59:51 2027 GMT
  host: www.navigate.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: api.navigateai.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Navigate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Navigate, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Navigate
provider_slug: navigate
slug: navigate-domain-security
source_filename: navigate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.navigate.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:59:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.navigateai.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: navigate.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: navigateai.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/navigate/security/navigate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- PropTech
- Construction
- Real Estate
- Artificial Intelligence
- Field Service Management
- Construction Technology
---
