---
api_specs:
- filename: fingerprint-event-search-api-openapi.yml
  format: yaml
  label: Fingerprint Event Search API
  slug: fingerprint-event-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerprint/openapi/fingerprint-event-search-api-openapi.yml
- filename: fingerprint-events-api-openapi.yml
  format: yaml
  label: Fingerprint Events API
  slug: fingerprint-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerprint/openapi/fingerprint-events-api-openapi.yml
- filename: fingerprint-related-visitors-api-openapi.yml
  format: yaml
  label: Fingerprint Related Visitors API
  slug: fingerprint-related-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerprint/openapi/fingerprint-related-visitors-api-openapi.yml
- filename: fingerprint-visitors-api-openapi.yml
  format: yaml
  label: Fingerprint Visitors API
  slug: fingerprint-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerprint/openapi/fingerprint-visitors-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fingerprint.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - notion
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fpjs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 03:53:35 2027 GMT
  host: fingerprint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: dev.fingerprint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.fpjs.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fingerprint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fingerprint, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fingerprint
provider_slug: fingerprint
slug: fingerprint-domain-security
source_filename: fingerprint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fingerprint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:53:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.fingerprint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.fpjs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fingerprint.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fpjs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fingerprint/security/fingerprint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Device Identification
- Fraud Prevention
- Bot Detection
- Smart Signals
- Identity
---
