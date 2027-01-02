---
api_specs:
- filename: uplisting-account-api-openapi.yml
  format: yaml
  label: Uplisting Account API
  slug: uplisting-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-account-api-openapi.yml
- filename: uplisting-availability-api-openapi.yml
  format: yaml
  label: Uplisting Availability API
  slug: uplisting-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-availability-api-openapi.yml
- filename: uplisting-bookings-api-openapi.yml
  format: yaml
  label: Uplisting Bookings API
  slug: uplisting-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-bookings-api-openapi.yml
- filename: uplisting-calendar-api-openapi.yml
  format: yaml
  label: Uplisting Calendar API
  slug: uplisting-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-calendar-api-openapi.yml
- filename: uplisting-guests-api-openapi.yml
  format: yaml
  label: Uplisting Guests API
  slug: uplisting-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-guests-api-openapi.yml
- filename: uplisting-messages-api-openapi.yml
  format: yaml
  label: Uplisting Messages API
  slug: uplisting-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-messages-api-openapi.yml
- filename: uplisting-properties-api-openapi.yml
  format: yaml
  label: Uplisting Properties API
  slug: uplisting-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-properties-api-openapi.yml
- filename: uplisting-rates-api-openapi.yml
  format: yaml
  label: Uplisting Rates API
  slug: uplisting-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-rates-api-openapi.yml
- filename: uplisting-webhooks-api-openapi.yml
  format: yaml
  label: Uplisting Webhooks API
  slug: uplisting-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplisting/openapi/uplisting-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "ssl.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uplisting.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 19:32:24 2027 GMT
  host: www.uplisting.io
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
- cert_expires: Mar  7 11:14:03 2027 GMT
  host: support.uplisting.io
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: connect.uplisting.io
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
name: Uplisting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uplisting, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Uplisting
provider_slug: uplisting
slug: uplisting-domain-security
source_filename: uplisting-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uplisting.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:32:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.uplisting.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:14:03 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: connect.uplisting.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uplisting.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild\
  \ \"ssl.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uplisting/security/uplisting-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vacation Rentals
- Short-Term Rental
- Channel Manager
- Property Management
- Booking
- Hospitality
---
