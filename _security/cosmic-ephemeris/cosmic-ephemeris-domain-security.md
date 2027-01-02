---
api_specs:
- filename: cosmic-ephemeris-calculations-api-openapi.yml
  format: yaml
  label: Cosmic Ephemeris Calculations API
  slug: cosmic-ephemeris-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmic-ephemeris/openapi/cosmic-ephemeris-calculations-api-openapi.yml
- filename: cosmic-ephemeris-interpretation-api-openapi.yml
  format: yaml
  label: Cosmic Ephemeris Interpretation API
  slug: cosmic-ephemeris-interpretation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmic-ephemeris/openapi/cosmic-ephemeris-interpretation-api-openapi.yml
- filename: cosmic-ephemeris-pro-timeline-api-openapi.yml
  format: yaml
  label: Cosmic Ephemeris Pro timeline API
  slug: cosmic-ephemeris-pro-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmic-ephemeris/openapi/cosmic-ephemeris-pro-timeline-api-openapi.yml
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
  domain: cosmicephemeris.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 22:37:12 2027 GMT
  host: cosmicephemeris.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 22:37:12 2027 GMT
  host: api.cosmicephemeris.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cosmic Ephemeris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cosmic Ephemeris, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cosmic Ephemeris
provider_slug: cosmic-ephemeris
slug: cosmic-ephemeris-domain-security
source_filename: cosmic-ephemeris-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cosmicephemeris.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:37:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cosmicephemeris.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:37:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cosmicephemeris.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cosmic-ephemeris/security/cosmic-ephemeris-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Astrology
- Developers
- Data
- U.S.-based
---
