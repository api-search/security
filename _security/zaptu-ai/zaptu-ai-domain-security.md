---
api_specs:
- filename: zaptu-ai-health-api-openapi.yml
  format: yaml
  label: Zaptu Health API
  slug: zaptu-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaptu-ai/openapi/zaptu-ai-health-api-openapi.yml
- filename: zaptu-ai-intake-api-openapi.yml
  format: yaml
  label: Zaptu Intake API
  slug: zaptu-ai-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaptu-ai/openapi/zaptu-ai-intake-api-openapi.yml
- filename: zaptu-ai-services-api-openapi.yml
  format: yaml
  label: Zaptu Services API
  slug: zaptu-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaptu-ai/openapi/zaptu-ai-services-api-openapi.yml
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
  domain: zaptu.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 15:48:22 2027 GMT
  host: zaptu.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 22:03:11 2027 GMT
  host: api.zaptu.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zaptu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zaptu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zaptu
provider_slug: zaptu-ai
slug: zaptu-ai-domain-security
source_filename: zaptu-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zaptu.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:48:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.zaptu.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 22:03:11 2027 GMT\n  hsts: false\ndomains:\n- domain: zaptu.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zaptu-ai/security/zaptu-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Home Services
- Marketplace
- Consumer Platform
- Service Requests
- AI Integration
---
