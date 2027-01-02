---
api_specs:
- filename: aivideocheck-net-account-api-openapi.yml
  format: yaml
  label: AI Video Check Account API
  slug: aivideocheck-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivideocheck-net/openapi/aivideocheck-net-account-api-openapi.yml
- filename: aivideocheck-net-checks-api-openapi.yml
  format: yaml
  label: AI Video Check Checks API
  slug: aivideocheck-net-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivideocheck-net/openapi/aivideocheck-net-checks-api-openapi.yml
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
  domain: aivideocheck.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 10:38:36 2027 GMT
  host: aivideocheck.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 20:48:25 2027 GMT
  host: www.aivideocheck.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:55:26 2027 GMT
  host: api.aivideocheck.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AI Video Check Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Video Check, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AI Video Check
provider_slug: aivideocheck-net
slug: aivideocheck-net-domain-security
source_filename: aivideocheck-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aivideocheck.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:38:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.aivideocheck.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 20:48:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.aivideocheck.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:55:26 2027 GMT\n  hsts: null\ndomains:\n- domain: aivideocheck.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aivideocheck-net/security/aivideocheck-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Detection
- Ukrainian
- Services
---
