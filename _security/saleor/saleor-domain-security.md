---
api_specs:
- filename: saleor-saleor-graphql-api-api-openapi.yml
  format: yaml
  label: Saleor GraphQL API
  slug: saleor-saleor-graphql-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saleor/openapi/saleor-saleor-graphql-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:saleor-cloud@saleor.io"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: saleor.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - slack
hosts:
- cert_expires: Jan 30 03:38:21 2027 GMT
  host: saleor.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 07:43:53 2027 GMT
  host: docs.saleor.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 25 05:34:42 2027 GMT
  host: cloud.saleor.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Saleor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saleor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Saleor
provider_slug: saleor
slug: saleor-domain-security
source_filename: saleor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saleor.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:38:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.saleor.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 07:43:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cloud.saleor.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 05:34:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: saleor.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:saleor-cloud@saleor.io\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saleor/security/saleor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commerce
- Headless
- E-Commerce
- GraphQL
- Open Source
- Python
- TypeScript
---
