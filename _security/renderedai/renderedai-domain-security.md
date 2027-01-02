---
api_specs:
- filename: renderedai-openapi-generated.yml
  format: yaml
  label: Rendered.ai API
  slug: renderedai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renderedai/openapi/_ae-authored/renderedai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rendered.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 21 15:05:01 2027 GMT
  host: rendered.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rendered.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rendered.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rendered.ai
provider_slug: renderedai
slug: renderedai-domain-security
source_filename: renderedai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rendered.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 15:05:01 2027 GMT\n  hsts: false\ndomains:\n- domain: rendered.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/renderedai/security/renderedai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Synthetic Data
- Computer Vision
- Artificial Intelligence
- Machine Learning
---
