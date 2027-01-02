---
api_specs:
- filename: meteoro-io-meteoro-api-openapi.yml
  format: yaml
  label: Meteoro Minerals Meteoro API
  slug: meteoro-io-meteoro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteoro-io/openapi/meteoro-io-meteoro-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meteoro.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 22:35:17 2027 GMT
  host: meteoro.io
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
name: Meteoro Minerals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meteoro Minerals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Meteoro Minerals
provider_slug: meteoro-io
slug: meteoro-io-domain-security
source_filename: meteoro-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meteoro.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 22:35:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: meteoro.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meteoro-io/security/meteoro-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mining
- Construction Materials
- Aggregates
- Colombia
- MCP
- Agents
- Read Only
---
