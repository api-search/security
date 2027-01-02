---
api_specs:
- filename: mpsapi-com-openapi-generated.yml
  format: yaml
  label: mpsapi-com API
  slug: mpsapi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mpsapi-com/openapi/_ae-authored/mpsapi-com-openapi-generated.yml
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
  domain: mpsapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 03:48:00 2027 GMT
  host: mpsapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.mpsapi.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: mpsapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mpsapi-com, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: mpsapi-com
provider_slug: mpsapi-com
slug: mpsapi-com-domain-security
source_filename: mpsapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mpsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 03:48:00 2027 GMT\n  hsts: false\n- host: api.mpsapi.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mpsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mpsapi-com/security/mpsapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Proxy
- Mobile
- Residential
- Reseller
---
