---
api_specs:
- filename: msnr-create-jp-openapi.yml
  format: yaml
  label: Symbiosis Agora Public API
  slug: symbiosis-agora-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/msnr-create-jp/openapi/msnr-create-jp-openapi.yml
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
  domain: msnr-create.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 01:33:08 2027 GMT
  host: msnr-create.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 09:43:06 2027 GMT
  host: symbiosis.msnr-create.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MSNR Create Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MSNR Create, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MSNR Create
provider_slug: msnr-create-jp
slug: msnr-create-jp-domain-security
source_filename: msnr-create-jp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: msnr-create.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 01:33:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: symbiosis.msnr-create.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:43:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: msnr-create.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/msnr-create-jp/security/msnr-create-jp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Music
- Creative
- Japan
- MCP
- Agents
- OpenAPI
---
