---
api_specs:
- filename: trimcarbon-com-account-api-openapi.yml
  format: yaml
  label: TrimCarbon Account API
  slug: trimcarbon-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimcarbon-com/openapi/trimcarbon-com-account-api-openapi.yml
- filename: trimcarbon-com-offsets-api-openapi.yml
  format: yaml
  label: TrimCarbon Offsets API
  slug: trimcarbon-com-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimcarbon-com/openapi/trimcarbon-com-offsets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trimcarbon.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 11 09:51:01 2027 GMT
  host: trimcarbon.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TrimCarbon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrimCarbon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: TrimCarbon
provider_slug: trimcarbon-com
slug: trimcarbon-com-domain-security
source_filename: trimcarbon-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trimcarbon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:51:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trimcarbon.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trimcarbon-com/security/trimcarbon-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Aviation
- Carbon Offset
- Pilot Tools
---
