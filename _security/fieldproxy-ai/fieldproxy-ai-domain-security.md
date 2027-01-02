---
api_specs:
- filename: fieldproxy-ai-openapi-generated.yml
  format: yaml
  label: Fieldproxy API
  slug: fieldproxy-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldproxy-ai/openapi/_ae-authored/fieldproxy-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fieldproxy.ai
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 12:05:44 2027 GMT
  host: fieldproxy.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 17:25:03 2027 GMT
  host: www.fieldproxy.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 09:34:20 2027 GMT
  host: api-india-1.fieldproxy.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fieldproxy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fieldproxy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fieldproxy
provider_slug: fieldproxy-ai
slug: fieldproxy-ai-domain-security
source_filename: fieldproxy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fieldproxy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:05:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.fieldproxy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:25:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-india-1.fieldproxy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:34:20 2027 GMT\n  hsts: null\ndomains:\n- domain: fieldproxy.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fieldproxy-ai/security/fieldproxy-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Service Software
- Artificial Intelligence
- Scheduling
- Dispatch
- Invoicing
- Customer Portal
- Multi-language
---
