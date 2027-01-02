---
api_specs:
- filename: ch-robinson-worldwide-authentication-api-openapi.yml
  format: yaml
  label: C.H. Robinson Authentication API
  slug: ch-robinson-worldwide-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-authentication-api-openapi.yml
- filename: ch-robinson-worldwide-documents-api-openapi.yml
  format: yaml
  label: C.H. Robinson Documents API
  slug: ch-robinson-worldwide-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-documents-api-openapi.yml
- filename: ch-robinson-worldwide-events-api-openapi.yml
  format: yaml
  label: C.H. Robinson Events API
  slug: ch-robinson-worldwide-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-events-api-openapi.yml
- filename: ch-robinson-worldwide-financials-api-openapi.yml
  format: yaml
  label: C.H. Robinson Financials API
  slug: ch-robinson-worldwide-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-financials-api-openapi.yml
- filename: ch-robinson-worldwide-labels-api-openapi.yml
  format: yaml
  label: C.H. Robinson Labels API
  slug: ch-robinson-worldwide-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-labels-api-openapi.yml
- filename: ch-robinson-worldwide-orders-and-booking-api-openapi.yml
  format: yaml
  label: C.H. Robinson Orders and Booking API
  slug: ch-robinson-worldwide-orders-and-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-orders-and-booking-api-openapi.yml
- filename: ch-robinson-worldwide-rating-api-openapi.yml
  format: yaml
  label: C.H. Robinson Rating API
  slug: ch-robinson-worldwide-rating-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-rating-api-openapi.yml
- filename: ch-robinson-worldwide-shipments-api-openapi.yml
  format: yaml
  label: C.H. Robinson Shipments API
  slug: ch-robinson-worldwide-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-shipments-api-openapi.yml
- filename: ch-robinson-worldwide-visibility-api-openapi.yml
  format: yaml
  label: C.H. Robinson Visibility API
  slug: ch-robinson-worldwide-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ch-robinson-worldwide/openapi/ch-robinson-worldwide-visibility-api-openapi.yml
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
  domain: chrobinson.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: navisphere.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  2 05:49:18 2027 GMT
  host: www.chrobinson.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 05:04:23 2027 GMT
  host: developer.chrobinson.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 06:00:08 2027 GMT
  host: api.navisphere.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: C.H. Robinson Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for C.H. Robinson, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: C.H. Robinson
provider_slug: ch-robinson-worldwide
slug: ch-robinson-worldwide-domain-security
source_filename: ch-robinson-worldwide-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chrobinson.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:49:18 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: developer.chrobinson.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:04:23 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: api.navisphere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:00:08 2027 GMT\n  hsts: null\ndomains:\n- domain: chrobinson.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: navisphere.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ch-robinson-worldwide/security/ch-robinson-worldwide-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freight
- Logistics
- Shipping
- Supply Chain
- Transportation
- Transportation Management
- Fortune 500
---
