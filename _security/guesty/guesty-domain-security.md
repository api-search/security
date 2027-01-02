---
api_specs:
- filename: guesty-calendars-api-openapi.yml
  format: yaml
  label: Guesty Calendars API
  slug: guesty-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guesty/openapi/guesty-calendars-api-openapi.yml
- filename: guesty-conversations-api-openapi.yml
  format: yaml
  label: Guesty Conversations API
  slug: guesty-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guesty/openapi/guesty-conversations-api-openapi.yml
- filename: guesty-guests-api-openapi.yml
  format: yaml
  label: Guesty Guests API
  slug: guesty-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guesty/openapi/guesty-guests-api-openapi.yml
- filename: guesty-listings-api-openapi.yml
  format: yaml
  label: Guesty Listings API
  slug: guesty-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guesty/openapi/guesty-listings-api-openapi.yml
- filename: guesty-reservations-api-openapi.yml
  format: yaml
  label: Guesty Reservations API
  slug: guesty-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guesty/openapi/guesty-reservations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: guesty.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Mar  4 05:45:40 2027 GMT
  host: open-api-docs.guesty.com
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
- cert_expires: May  3 23:59:59 2027 GMT
  host: www.guesty.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 00:10:55 2027 GMT
  host: open-api.guesty.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Guesty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guesty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Guesty
provider_slug: guesty
slug: guesty-domain-security
source_filename: guesty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: open-api-docs.guesty.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:45:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.guesty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: open-api.guesty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 23 00:10:55 2027 GMT\n  hsts: null\ndomains:\n- domain: guesty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guesty/security/guesty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Booking
- Hospitality
- Property Management
- Reservations
- Short-Term Rental
- Vacation Rentals
---
