---
api_specs:
- filename: nas-company-ai-discovery-api-openapi.yml
  format: yaml
  label: Nas AI discovery API
  slug: nas-company-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nas-company/openapi/nas-company-ai-discovery-api-openapi.yml
- filename: nas-company-developer-discovery-api-openapi.yml
  format: yaml
  label: Nas Developer discovery API
  slug: nas-company-developer-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nas-company/openapi/nas-company-developer-discovery-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nas.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 23 01:45:35 2027 GMT
  host: nas.io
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
name: Nas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nas
provider_slug: nas-company
slug: nas-company-domain-security
source_filename: nas-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nas.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:45:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nas.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nas-company/security/nas-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Marketing
- Automation
- Software-as-a-Service
---
