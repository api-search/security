---
api_specs:
- filename: secfeedapi-com-api-openapi.json
  format: json
  label: SecFeed API API
  slug: secfeed-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secfeedapi-com/openapi/_original/secfeedapi-com-api-openapi.json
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
  domain: secfeedapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 01:59:13 2027 GMT
  host: secfeedapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: secfeedapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for secfeedapi-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: secfeedapi-com
provider_slug: secfeedapi-com
slug: secfeedapi-com-domain-security
source_filename: secfeedapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secfeedapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 01:59:13 2027 GMT\n  hsts: null\ndomains:\n- domain: secfeedapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secfeedapi-com/security/secfeedapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- SEC
- EDGAR
- Data
- Finance
---
