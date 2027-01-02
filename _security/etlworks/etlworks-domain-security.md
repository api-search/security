---
api_specs:
- filename: etlworks-openapi-generated.yml
  format: yaml
  label: Etlworks API
  slug: etlworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etlworks/openapi/_ae-authored/etlworks-openapi-generated.yml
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
  domain: etlworks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Mar 13 23:34:34 2027 GMT
  host: etlworks.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 19 14:17:09 2027 GMT
  host: app.etlworks.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Etlworks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Etlworks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Etlworks
provider_slug: etlworks
slug: etlworks-domain-security
source_filename: etlworks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: etlworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 13 23:34:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: app.etlworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:17:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: etlworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/etlworks/security/etlworks-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Data Integration
- ETL
- Cloud
---
