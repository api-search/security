---
api_specs:
- filename: wetravel-access-token-api-openapi.yml
  format: yaml
  label: WeTravel Access token API
  slug: wetravel-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-access-token-api-openapi.yml
- filename: wetravel-add-ons-api-openapi.yml
  format: yaml
  label: WeTravel Add-ons API
  slug: wetravel-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-add-ons-api-openapi.yml
- filename: wetravel-discounts-api-openapi.yml
  format: yaml
  label: WeTravel Discounts API
  slug: wetravel-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-discounts-api-openapi.yml
- filename: wetravel-images-api-openapi.yml
  format: yaml
  label: WeTravel Images API
  slug: wetravel-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-images-api-openapi.yml
- filename: wetravel-included-items-api-openapi.yml
  format: yaml
  label: WeTravel Included items API
  slug: wetravel-included-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-included-items-api-openapi.yml
- filename: wetravel-leads-api-openapi.yml
  format: yaml
  label: WeTravel Leads API
  slug: wetravel-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-leads-api-openapi.yml
- filename: wetravel-not-included-items-api-openapi.yml
  format: yaml
  label: WeTravel Not Included items API
  slug: wetravel-not-included-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-not-included-items-api-openapi.yml
- filename: wetravel-orders-api-openapi.yml
  format: yaml
  label: WeTravel Orders API
  slug: wetravel-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-orders-api-openapi.yml
- filename: wetravel-packages-api-openapi.yml
  format: yaml
  label: WeTravel Packages API
  slug: wetravel-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-packages-api-openapi.yml
- filename: wetravel-paragraphs-api-openapi.yml
  format: yaml
  label: WeTravel Paragraphs API
  slug: wetravel-paragraphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-paragraphs-api-openapi.yml
- filename: wetravel-participant-information-api-openapi.yml
  format: yaml
  label: WeTravel Participant Information API
  slug: wetravel-participant-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-participant-information-api-openapi.yml
- filename: wetravel-payment-links-api-openapi.yml
  format: yaml
  label: WeTravel Payment Links API
  slug: wetravel-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-payment-links-api-openapi.yml
- filename: wetravel-payment-plans-api-openapi.yml
  format: yaml
  label: WeTravel Payment Plans API
  slug: wetravel-payment-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-payment-plans-api-openapi.yml
- filename: wetravel-suppliers-api-openapi.yml
  format: yaml
  label: WeTravel Suppliers API
  slug: wetravel-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-suppliers-api-openapi.yml
- filename: wetravel-transactions-api-openapi.yml
  format: yaml
  label: WeTravel Transactions API
  slug: wetravel-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-transactions-api-openapi.yml
- filename: wetravel-trip-overview-api-openapi.yml
  format: yaml
  label: WeTravel Trip Overview API
  slug: wetravel-trip-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-trip-overview-api-openapi.yml
- filename: wetravel-trips-api-openapi.yml
  format: yaml
  label: WeTravel Trips API
  slug: wetravel-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetravel/openapi/wetravel-trips-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wetravel.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Mar  6 19:39:55 2027 GMT
  host: www.wetravel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 15:46:01 2027 GMT
  host: developer.wetravel.com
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
- cert_expires: Feb  5 14:21:05 2027 GMT
  host: api.wetravel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WeTravel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WeTravel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: WeTravel
provider_slug: wetravel
slug: wetravel-domain-security
source_filename: wetravel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wetravel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 19:39:55 2027 GMT\n  hsts: null\n- host: developer.wetravel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:46:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wetravel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:21:05 2027 GMT\n  hsts: null\ndomains:\n- domain: wetravel.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n\
  \  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wetravel/security/wetravel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Business Applications
- Travel
- Booking
- Payments
- Trip Management
- Tour Operators
- Travel Technology
---
