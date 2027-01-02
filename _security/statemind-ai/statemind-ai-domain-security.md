---
api_specs:
- filename: statemind-ai-info-api-openapi.yml
  format: yaml
  label: StateMind.AI Info API
  slug: statemind-ai-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statemind-ai/openapi/statemind-ai-info-api-openapi.yml
- filename: statemind-ai-validate-api-openapi.yml
  format: yaml
  label: StateMind.AI Validate API
  slug: statemind-ai-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statemind-ai/openapi/statemind-ai-validate-api-openapi.yml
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
  domain: statemind.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 07:51:16 2027 GMT
  host: statemind.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 20:13:17 2027 GMT
  host: api.statemind.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StateMind.AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StateMind.AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: StateMind.AI
provider_slug: statemind-ai
slug: statemind-ai-domain-security
source_filename: statemind-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statemind.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:51:16 2027 GMT\n  hsts: false\n- host: api.statemind.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:13:17 2027 GMT\n  hsts: null\ndomains:\n- domain: statemind.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statemind-ai/security/statemind-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Concept Design
- Code Generation
- Maritime Risk
- Explainable AI
---
