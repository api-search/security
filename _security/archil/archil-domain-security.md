---
api_specs:
- filename: archil-api-tokens-api-openapi.yml
  format: yaml
  label: Archil API Tokens API
  slug: archil-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archil/openapi/archil-api-tokens-api-openapi.yml
- filename: archil-disk-users-api-openapi.yml
  format: yaml
  label: Archil Disk Users API
  slug: archil-disk-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archil/openapi/archil-disk-users-api-openapi.yml
- filename: archil-disks-api-openapi.yml
  format: yaml
  label: Archil Disks API
  slug: archil-disks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archil/openapi/archil-disks-api-openapi.yml
- filename: archil-serverless-execution-api-openapi.yml
  format: yaml
  label: Archil Serverless Execution API
  slug: archil-serverless-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archil/openapi/archil-serverless-execution-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: archil.com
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
hosts:
- cert_expires: Feb 25 13:23:25 2027 GMT
  host: archil.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 13:00:17 2027 GMT
  host: docs.archil.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: control.green.us-east-1.aws.prod.archil.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Archil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Archil, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Archil
provider_slug: archil
slug: archil-domain-security
source_filename: archil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: archil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:23:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.archil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:00:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: control.green.us-east-1.aws.prod.archil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: archil.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/archil/security/archil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud Storage
- Filesystem
- Object Storage
- Artificial Intelligence
- Infrastructure
- Developer Tools
- Serverless
- Data
- S3
---
