---
api_specs:
- filename: carejobs-now-pay-api-openapi.yml
  format: yaml
  label: CareJobs.Now Pay API
  slug: carejobs-now-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carejobs-now/openapi/carejobs-now-pay-api-openapi.yml
- filename: carejobs-now-roles-api-openapi.yml
  format: yaml
  label: CareJobs.Now Roles API
  slug: carejobs-now-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carejobs-now/openapi/carejobs-now-roles-api-openapi.yml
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
  domain: carejobs.now
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 00:03:47 2027 GMT
  host: carejobs.now
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.carejobs.now
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CareJobs.Now Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CareJobs.Now, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: CareJobs.Now
provider_slug: carejobs-now
slug: carejobs-now-domain-security
source_filename: carejobs-now-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carejobs.now\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:03:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.carejobs.now\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: carejobs.now\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carejobs-now/security/carejobs-now-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Job
- Data
- Transparency
- US
---
