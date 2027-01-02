---
api_specs:
- filename: horoscope-api-calendar-api-openapi.yml
  format: yaml
  label: Horoscope API Calendar API
  slug: horoscope-api-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horoscope-api/openapi/horoscope-api-calendar-api-openapi.yml
- filename: horoscope-api-horoscopes-api-openapi.yml
  format: yaml
  label: Horoscope API Horoscopes API
  slug: horoscope-api-horoscopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horoscope-api/openapi/horoscope-api-horoscopes-api-openapi.yml
- filename: horoscope-api-planetary-data-api-openapi.yml
  format: yaml
  label: Horoscope API Planetary data API
  slug: horoscope-api-planetary-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horoscope-api/openapi/horoscope-api-planetary-data-api-openapi.yml
- filename: horoscope-api-tarot-api-openapi.yml
  format: yaml
  label: Horoscope API Tarot API
  slug: horoscope-api-tarot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horoscope-api/openapi/horoscope-api-tarot-api-openapi.yml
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
  domain: freehoroscopeapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 05:29:34 2027 GMT
  host: freehoroscopeapi.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Horoscope API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Horoscope API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Horoscope API
provider_slug: horoscope-api
slug: horoscope-api-domain-security
source_filename: horoscope-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freehoroscopeapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:29:34 2027 GMT\n  hsts: false\ndomains:\n- domain: freehoroscopeapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/horoscope-api/security/horoscope-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Astrology
- Content
- Horoscope
- Zodiac
---
