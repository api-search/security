---
api_specs:
- filename: edgedbinc-openapi-generated.yml
  format: yaml
  label: Gel Data Inc. API
  slug: edgedbinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgedbinc/openapi/_ae-authored/edgedbinc-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geldata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Mar 16 01:40:25 2027 GMT
  host: www.geldata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 18:55:24 2027 GMT
  host: docs.geldata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 15:17:41 2027 GMT
  host: packages.geldata.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gel Data Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gel Data Inc., probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gel Data Inc.
provider_slug: edgedbinc
slug: edgedbinc-domain-security
source_filename: edgedbinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geldata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 01:40:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.geldata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:55:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: packages.geldata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 15:17:41 2027 GMT\n  hsts: false\ndomains:\n- domain: geldata.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edgedbinc/security/edgedbinc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- GraphQL
- PostgreSQL
- Open Source
- Cloud
---
