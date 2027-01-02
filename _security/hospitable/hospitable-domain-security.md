---
api_specs:
- filename: hospitable-calendar-api-openapi.yml
  format: yaml
  label: Hospitable Calendar API
  slug: hospitable-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitable/openapi/hospitable-calendar-api-openapi.yml
- filename: hospitable-listings-api-openapi.yml
  format: yaml
  label: Hospitable Listings API
  slug: hospitable-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitable/openapi/hospitable-listings-api-openapi.yml
- filename: hospitable-messages-api-openapi.yml
  format: yaml
  label: Hospitable Messages API
  slug: hospitable-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitable/openapi/hospitable-messages-api-openapi.yml
- filename: hospitable-properties-api-openapi.yml
  format: yaml
  label: Hospitable Properties API
  slug: hospitable-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitable/openapi/hospitable-properties-api-openapi.yml
- filename: hospitable-reservations-api-openapi.yml
  format: yaml
  label: Hospitable Reservations API
  slug: hospitable-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitable/openapi/hospitable-reservations-api-openapi.yml
- filename: hospitable-reviews-api-openapi.yml
  format: yaml
  label: Hospitable Reviews API
  slug: hospitable-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitable/openapi/hospitable-reviews-api-openapi.yml
- filename: hospitable-user-api-openapi.yml
  format: yaml
  label: Hospitable User API
  slug: hospitable-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitable/openapi/hospitable-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hospitable.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  6 04:47:01 2027 GMT
  host: hospitable.com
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
- cert_expires: Jan 21 10:37:57 2027 GMT
  host: developer.hospitable.com
  hsts: null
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
- cert_expires: Feb  3 13:56:38 2027 GMT
  host: public.api.hospitable.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hospitable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hospitable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Hospitable
provider_slug: hospitable
slug: hospitable-domain-security
source_filename: hospitable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hospitable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 04:47:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.hospitable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:37:57 2027 GMT\n  hsts: null\n- host: public.api.hospitable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:56:38 2027 GMT\n  hsts: null\ndomains:\n- domain: hospitable.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hospitable/security/hospitable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Vacation Rentals
- Short-Term Rental
- Property Management
- Airbnb
- Hospitality
- Automation
---
