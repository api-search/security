---
api_specs:
- filename: raute-io-drivers-api-openapi.yml
  format: yaml
  label: raute-io Drivers API
  slug: raute-io-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raute-io/openapi/raute-io-drivers-api-openapi.yml
- filename: raute-io-orders-api-openapi.yml
  format: yaml
  label: raute-io Orders API
  slug: raute-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raute-io/openapi/raute-io-orders-api-openapi.yml
- filename: raute-io-tracking-api-openapi.yml
  format: yaml
  label: raute-io Tracking API
  slug: raute-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raute-io/openapi/raute-io-tracking-api-openapi.yml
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
  domain: raute.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 09:53:52 2027 GMT
  host: raute.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 10:01:02 2027 GMT
  host: www.raute.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: raute-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for raute-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: raute-io
provider_slug: raute-io
slug: raute-io-domain-security
source_filename: raute-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: raute.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:53:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.raute.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:01:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: raute.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raute-io/security/raute-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Delivery
- Route Planning
- Artificial Intelligence
- Fleet Management
---
