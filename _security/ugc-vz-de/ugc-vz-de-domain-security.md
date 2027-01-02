---
api_specs:
- filename: ugc-vz-de-creators-api-openapi.yml
  format: yaml
  label: UGC VZ Creators API
  slug: ugc-vz-de-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-creators-api-openapi.yml
- filename: ugc-vz-de-meta-api-openapi.yml
  format: yaml
  label: UGC VZ Meta API
  slug: ugc-vz-de-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-meta-api-openapi.yml
- filename: ugc-vz-de-outreach-api-openapi.yml
  format: yaml
  label: UGC VZ Outreach API
  slug: ugc-vz-de-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-outreach-api-openapi.yml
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
  domain: ugc-vz.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 10:27:30 2027 GMT
  host: ugc-vz.de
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
name: UGC VZ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UGC VZ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: UGC VZ
provider_slug: ugc-vz-de
slug: ugc-vz-de-domain-security
source_filename: ugc-vz-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ugc-vz.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:27:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ugc-vz.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ugc-vz-de/security/ugc-vz-de-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- UGC
- Video Marketing
- Creator Economy
- DACH
---
