---
api_specs:
- filename: buzzradr-com-api-openapi.yml
  format: yaml
  label: BuzzRadr Public HOT API API
  slug: buzzradr-public-hot-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buzzradr-com/openapi/_original/buzzradr-com-api-openapi.yml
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
  domain: buzzradr.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 01:59:40 2027 GMT
  host: buzzradr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BuzzRadr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuzzRadr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BuzzRadr
provider_slug: buzzradr-com
slug: buzzradr-com-domain-security
source_filename: buzzradr-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buzzradr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:59:40 2027 GMT\n  hsts: null\ndomains:\n- domain: buzzradr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buzzradr-com/security/buzzradr-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Trend Monitoring
- Content Analytics
- Market Intelligence
- Artificial Intelligence
---
