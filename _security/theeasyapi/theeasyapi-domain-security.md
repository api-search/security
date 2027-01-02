---
api_specs:
- filename: theeasyapi-openapi-generated.yml
  format: yaml
  label: The Easy API API
  slug: theeasyapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theeasyapi/openapi/_ae-authored/theeasyapi-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: theeasyapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 14:29:08 2027 GMT
  host: theeasyapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 02:20:58 2027 GMT
  host: xmlfeed.theeasyapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Easy API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Easy API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: The Easy API
provider_slug: theeasyapi
slug: theeasyapi-domain-security
source_filename: theeasyapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theeasyapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 14:29:08 2027 GMT\n  hsts: false\n- host: xmlfeed.theeasyapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:20:58 2027 GMT\n  hsts: null\ndomains:\n- domain: theeasyapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theeasyapi/security/theeasyapi-domain-security.yml
summary_line: TLSv1.3
tags:
- Data
- Integration
- Developer Tools
- Services
---
