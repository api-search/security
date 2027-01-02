---
api_specs:
- filename: movementors-com-auth-api-openapi.yml
  format: yaml
  label: MoveMentors Auth API
  slug: movementors-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-auth-api-openapi.yml
- filename: movementors-com-bookings-api-openapi.yml
  format: yaml
  label: MoveMentors Bookings API
  slug: movementors-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-bookings-api-openapi.yml
- filename: movementors-com-classes-api-openapi.yml
  format: yaml
  label: MoveMentors Classes API
  slug: movementors-com-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-classes-api-openapi.yml
- filename: movementors-com-notifications-api-openapi.yml
  format: yaml
  label: MoveMentors Notifications API
  slug: movementors-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-notifications-api-openapi.yml
- filename: movementors-com-public-api-openapi.yml
  format: yaml
  label: MoveMentors Public API
  slug: movementors-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-public-api-openapi.yml
- filename: movementors-com-public-api-v1-api-openapi.yml
  format: yaml
  label: MoveMentors Public API v1 API
  slug: movementors-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-public-api-v1-api-openapi.yml
- filename: movementors-com-push-api-openapi.yml
  format: yaml
  label: MoveMentors Push API
  slug: movementors-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-push-api-openapi.yml
- filename: movementors-com-reviews-api-openapi.yml
  format: yaml
  label: MoveMentors Reviews API
  slug: movementors-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-reviews-api-openapi.yml
- filename: movementors-com-search-api-openapi.yml
  format: yaml
  label: MoveMentors Search API
  slug: movementors-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-search-api-openapi.yml
- filename: movementors-com-settings-api-openapi.yml
  format: yaml
  label: MoveMentors Settings API
  slug: movementors-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-settings-api-openapi.yml
- filename: movementors-com-upload-api-openapi.yml
  format: yaml
  label: MoveMentors Upload API
  slug: movementors-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movementors-com/openapi/movementors-com-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: movementors.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: movementors.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
hosts:
- cert_expires: Feb 20 07:54:43 2027 GMT
  host: movementors.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MoveMentors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MoveMentors, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: MoveMentors
provider_slug: movementors-com
slug: movementors-com-domain-security
source_filename: movementors-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: movementors.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:54:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: movementors.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: movementors.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/movementors-com/security/movementors-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Wellness
- Booking
- Yoga
- Pilates
- Independent
---
