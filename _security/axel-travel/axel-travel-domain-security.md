---
api_specs:
- filename: axel-travel-account-api-openapi.yml
  format: yaml
  label: Axel Travel Account API
  slug: axel-travel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-account-api-openapi.yml
- filename: axel-travel-flights-api-openapi.yml
  format: yaml
  label: Axel Travel Flights API
  slug: axel-travel-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-flights-api-openapi.yml
- filename: axel-travel-hotels-api-openapi.yml
  format: yaml
  label: Axel Travel Hotels API
  slug: axel-travel-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-hotels-api-openapi.yml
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
  domain: helloaxel.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 11 11:47:27 2027 GMT
  host: helloaxel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 02:29:35 2027 GMT
  host: api.helloaxel.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Axel Travel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axel Travel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Axel Travel
provider_slug: axel-travel
slug: axel-travel-domain-security
source_filename: axel-travel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helloaxel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:47:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.helloaxel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:29:35 2027 GMT\n  hsts: null\ndomains:\n- domain: helloaxel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axel-travel/security/axel-travel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Artificial Intelligence
- Booking
- Flights
- Hotels
---
