---
api_specs:
- filename: awattar-market-data-api-openapi.yml
  format: yaml
  label: aWATTar Market Data API
  slug: awattar-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awattar/openapi/awattar-market-data-api-openapi.yml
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
  domain: awattar.at
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: awattar.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 22:41:59 2027 GMT
  host: www.awattar.at
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 22:41:59 2027 GMT
  host: api.awattar.at
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 22:43:14 2027 GMT
  host: api.awattar.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: aWATTar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for aWATTar, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: aWATTar
provider_slug: awattar
slug: awattar-domain-security
source_filename: awattar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.awattar.at\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:41:59 2027 GMT\n  hsts: false\n- host: api.awattar.at\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:41:59 2027 GMT\n  hsts: null\n- host: api.awattar.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:43:14 2027 GMT\n  hsts: null\ndomains:\n- domain: awattar.at\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: awattar.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/awattar/security/awattar-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Electricity
- Energy
- Spot Price
- EPEX Spot
- Dynamic Pricing
- Austria
- Germany
- Smart Energy
- IoT
---
