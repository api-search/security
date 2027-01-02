---
api_specs:
- filename: screenshotone-account-api-openapi.yml
  format: yaml
  label: ScreenshotOne Account API
  slug: screenshotone-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenshotone/openapi/screenshotone-account-api-openapi.yml
- filename: screenshotone-animations-api-openapi.yml
  format: yaml
  label: ScreenshotOne Animations API
  slug: screenshotone-animations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenshotone/openapi/screenshotone-animations-api-openapi.yml
- filename: screenshotone-screenshots-api-openapi.yml
  format: yaml
  label: ScreenshotOne Screenshots API
  slug: screenshotone-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenshotone/openapi/screenshotone-screenshots-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: screenshotone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 17 18:59:17 2027 GMT
  host: screenshotone.com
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
- cert_expires: Feb 15 20:59:27 2027 GMT
  host: api.screenshotone.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ScreenshotOne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScreenshotOne, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ScreenshotOne
provider_slug: screenshotone
slug: screenshotone-domain-security
source_filename: screenshotone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: screenshotone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 18:59:17 2027 GMT\n  hsts: false\n- host: api.screenshotone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:59:27 2027 GMT\n  hsts: null\ndomains:\n- domain: screenshotone.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/screenshotone/security/screenshotone-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Image
- Screenshots
- Web Rendering
---
