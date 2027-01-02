---
api_specs:
- filename: rte-france-openapi-generated.yml
  format: yaml
  label: RTE Consumption API
  slug: consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rte-france/openapi/_ae-authored/rte-france-openapi-generated.yml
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
  domain: rte-france.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- host: www.rte-france.com
  https: false
  https_record:
    present: false
- cert_expires: Jun 24 08:21:06 2027 GMT
  host: data.rte-france.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 18 07:26:29 2027 GMT
  host: digital.iservices.rte-france.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RTE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RTE, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RTE
provider_slug: rte-france
slug: rte-france-domain-security
source_filename: rte-france-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rte-france.com\n  https_record:\n    present: false\n  https: false\n- host: data.rte-france.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 24 08:21:06 2027 GMT\n  hsts: false\n- host: digital.iservices.rte-france.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 18 07:26:29 2027 GMT\n  hsts: null\ndomains:\n- domain: rte-france.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rte-france/security/rte-france-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Energy
- Electricity
- Transmission System Operator
- Open Data
- France
- Grid
---
