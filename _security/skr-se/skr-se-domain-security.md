---
api_specs:
- filename: skr-se-dataset-api-openapi.yml
  format: yaml
  label: Sveriges Kommuner och Regioner Dataset API
  slug: skr-se-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skr-se/openapi/skr-se-dataset-api-openapi.yml
- filename: skr-se-datasets-api-openapi.yml
  format: yaml
  label: Sveriges Kommuner och Regioner Datasets API
  slug: skr-se-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skr-se/openapi/skr-se-datasets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: skr.se
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: skl.se
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 02:08:12 2027 GMT
  host: skr.se
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 17:21:00 2027 GMT
  host: catalog.skl.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sveriges Kommuner och Regioner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sveriges Kommuner och Regioner, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Sveriges Kommuner och Regioner
provider_slug: skr-se
slug: skr-se-domain-security
source_filename: skr-se-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skr.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:08:12 2027 GMT\n  hsts: false\n- host: catalog.skl.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:21:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: skr.se\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: skl.se\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skr-se/security/skr-se-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Local Government
- Open Data
- Sweden
- Public Sector
- Statistics
- Healthcare
---
