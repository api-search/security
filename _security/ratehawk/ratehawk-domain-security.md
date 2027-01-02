---
api_specs:
- filename: ratehawk-booking-api-openapi.yml
  format: yaml
  label: RateHawk Booking API
  slug: ratehawk-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ratehawk/openapi/ratehawk-booking-api-openapi.yml
- filename: ratehawk-cancellation-api-openapi.yml
  format: yaml
  label: RateHawk Cancellation API
  slug: ratehawk-cancellation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ratehawk/openapi/ratehawk-cancellation-api-openapi.yml
- filename: ratehawk-hotel-content-api-openapi.yml
  format: yaml
  label: RateHawk Hotel Content API
  slug: ratehawk-hotel-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ratehawk/openapi/ratehawk-hotel-content-api-openapi.yml
- filename: ratehawk-hotel-search-api-openapi.yml
  format: yaml
  label: RateHawk Hotel Search API
  slug: ratehawk-hotel-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ratehawk/openapi/ratehawk-hotel-search-api-openapi.yml
- filename: ratehawk-orders-api-openapi.yml
  format: yaml
  label: RateHawk Orders API
  slug: ratehawk-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ratehawk/openapi/ratehawk-orders-api-openapi.yml
- filename: ratehawk-prebook-api-openapi.yml
  format: yaml
  label: RateHawk Prebook API
  slug: ratehawk-prebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ratehawk/openapi/ratehawk-prebook-api-openapi.yml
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
  domain: ratehawk.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - miro
  - notion
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emergingtravel.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - miro
  - notion
  - postman
hosts:
- cert_expires: Feb  1 15:27:05 2027 GMT
  host: www.ratehawk.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 17:01:30 2027 GMT
  host: docs.emergingtravel.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 09:17:17 2027 GMT
  host: api.worldota.net
  hsts: false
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
name: RateHawk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RateHawk, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RateHawk
provider_slug: ratehawk
slug: ratehawk-domain-security
source_filename: ratehawk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ratehawk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:27:05 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.emergingtravel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:01:30 2027 GMT\n  hsts: false\n- host: api.worldota.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:17:17 2027 GMT\n  hsts: false\ndomains:\n- domain: ratehawk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n\
  \  - google\n  - miro\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: emergingtravel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - miro\n  - notion\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ratehawk/security/ratehawk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Hotels
- Booking
- B2B
- Reservations
---
