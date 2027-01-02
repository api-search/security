---
api_specs:
- filename: outreachgenie-ai-content-api-openapi.yml
  format: yaml
  label: OutreachGenie Content API
  slug: outreachgenie-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outreachgenie-ai/openapi/outreachgenie-ai-content-api-openapi.yml
- filename: outreachgenie-ai-integration-api-openapi.yml
  format: yaml
  label: OutreachGenie Integration API
  slug: outreachgenie-ai-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outreachgenie-ai/openapi/outreachgenie-ai-integration-api-openapi.yml
- filename: outreachgenie-ai-profile-tracker-api-openapi.yml
  format: yaml
  label: OutreachGenie Profile Tracker API
  slug: outreachgenie-ai-profile-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outreachgenie-ai/openapi/outreachgenie-ai-profile-tracker-api-openapi.yml
- filename: outreachgenie-ai-runtime-api-openapi.yml
  format: yaml
  label: OutreachGenie Runtime API
  slug: outreachgenie-ai-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outreachgenie-ai/openapi/outreachgenie-ai-runtime-api-openapi.yml
- filename: outreachgenie-ai-writing-api-openapi.yml
  format: yaml
  label: OutreachGenie Writing API
  slug: outreachgenie-ai-writing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outreachgenie-ai/openapi/outreachgenie-ai-writing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: outreachgenie.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  3 19:53:52 2027 GMT
  host: outreachgenie.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 03:41:42 2027 GMT
  host: api.outreachgenie.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OutreachGenie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OutreachGenie, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: OutreachGenie
provider_slug: outreachgenie-ai
slug: outreachgenie-ai-domain-security
source_filename: outreachgenie-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: outreachgenie.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:53:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.outreachgenie.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 03:41:42 2027 GMT\n  hsts: null\ndomains:\n- domain: outreachgenie.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/outreachgenie-ai/security/outreachgenie-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Automation
- LinkedIn
- Outreach
- Artificial Intelligence
---
