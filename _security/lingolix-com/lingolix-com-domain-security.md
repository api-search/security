---
api_specs:
- filename: lingolix-com-pronunciation-api-openapi.yml
  format: yaml
  label: Lingolix Pronunciation API
  slug: lingolix-com-pronunciation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingolix-com/openapi/lingolix-com-pronunciation-api-openapi.yml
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
  domain: lingolix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 15:42:25 2027 GMT
  host: lingolix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 19:44:07 2027 GMT
  host: api.lingolix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lingolix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lingolix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lingolix
provider_slug: lingolix-com
slug: lingolix-com-domain-security
source_filename: lingolix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lingolix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:42:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lingolix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:44:07 2027 GMT\n  hsts: null\ndomains:\n- domain: lingolix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lingolix-com/security/lingolix-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Pronunciation
- Language
- Speech
- Artificial Intelligence
---
