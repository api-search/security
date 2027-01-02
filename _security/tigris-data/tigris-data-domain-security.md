---
api_specs:
- filename: tigris-data-buckets-api-openapi.yml
  format: yaml
  label: Tigris Buckets API
  slug: tigris-data-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tigris-data/openapi/tigris-data-buckets-api-openapi.yml
- filename: tigris-data-multipart-api-openapi.yml
  format: yaml
  label: Tigris Multipart API
  slug: tigris-data-multipart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tigris-data/openapi/tigris-data-multipart-api-openapi.yml
- filename: tigris-data-objects-api-openapi.yml
  format: yaml
  label: Tigris Objects API
  slug: tigris-data-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tigris-data/openapi/tigris-data-objects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tigrisdata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: storage.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 00:03:31 2027 GMT
  host: www.tigrisdata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 20:29:49 2027 GMT
  host: t3.storage.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:42:21 2027 GMT
  host: fly.storage.tigris.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tigris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tigris, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tigris
provider_slug: tigris-data
slug: tigris-data-domain-security
source_filename: tigris-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tigrisdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 00:03:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: t3.storage.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:29:49 2027 GMT\n  hsts: null\n- host: fly.storage.tigris.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:42:21 2027 GMT\n  hsts: null\ndomains:\n- domain: tigrisdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: storage.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tigris-data/security/tigris-data-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Object Storage
- S3 Compatible
- Storage
- Multi-Cloud
- Globally Distributed
---
