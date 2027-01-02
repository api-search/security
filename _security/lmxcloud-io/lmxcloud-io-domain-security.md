---
api_specs:
- filename: lmxcloud-io-openapi-generated.yml
  format: yaml
  label: LMX Cloud Inference API
  slug: lmx-cloud-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lmxcloud-io/openapi/_ae-authored/lmxcloud-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lmxcloud.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 13:38:44 2027 GMT
  host: lmxcloud.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LMX Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LMX Cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LMX Cloud
provider_slug: lmxcloud-io
slug: lmxcloud-io-domain-security
source_filename: lmxcloud-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lmxcloud.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:38:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lmxcloud.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lmxcloud-io/security/lmxcloud-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Inference
- OpenAI-Compatible
- DePIN
- x402
- MCP
- Crypto Payments
---
