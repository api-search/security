---
api_specs:
- filename: memtro-com-api-openapi.yml
  format: yaml
  label: Memtro API API
  slug: memtro-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memtro-com/openapi/_original/memtro-com-api-openapi.yml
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
  domain: memtro.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Jan 16 15:45:12 2027 GMT
  host: www.memtro.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.memtro.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 16 16:16:11 2027 GMT
  host: platform.memtro.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Memtro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Memtro, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Memtro
provider_slug: memtro-com
slug: memtro-com-domain-security
source_filename: memtro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.memtro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 15:45:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.memtro.com\n  https_record:\n    present: false\n  https: false\n- host: platform.memtro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 16:16:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: memtro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/memtro-com/security/memtro-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Memory
- Connectors
- Data Integration
---
