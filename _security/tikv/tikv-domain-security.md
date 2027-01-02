---
api_specs:
- filename: tikv-configuration-api-openapi.yml
  format: yaml
  label: TiKV Configuration API
  slug: tikv-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikv/openapi/tikv-configuration-api-openapi.yml
- filename: tikv-debug-api-openapi.yml
  format: yaml
  label: TiKV Debug API
  slug: tikv-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikv/openapi/tikv-debug-api-openapi.yml
- filename: tikv-metrics-api-openapi.yml
  format: yaml
  label: TiKV Metrics API
  slug: tikv-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikv/openapi/tikv-metrics-api-openapi.yml
- filename: tikv-regions-api-openapi.yml
  format: yaml
  label: TiKV Regions API
  slug: tikv-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikv/openapi/tikv-regions-api-openapi.yml
- filename: tikv-status-api-openapi.yml
  format: yaml
  label: TiKV Status API
  slug: tikv-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikv/openapi/tikv-status-api-openapi.yml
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
  domain: tikv.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 01:33:49 2027 GMT
  host: tikv.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TiKV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TiKV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TiKV
provider_slug: tikv
slug: tikv-domain-security
source_filename: tikv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tikv.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:33:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tikv.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tikv/security/tikv-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- ACID
- CNCF
- Database
- Distributed Systems
- Key-Value Store
- Open Source
- Rust
---
