---
api_specs:
- filename: groundlogic-ai-healthz-api-openapi.yml
  format: yaml
  label: GroundLogic AI Healthz API
  slug: groundlogic-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundlogic-ai/openapi/groundlogic-ai-healthz-api-openapi.yml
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
  domain: groundlogic.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 00:58:31 2027 GMT
  host: groundlogic.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GroundLogic AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GroundLogic AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GroundLogic AI
provider_slug: groundlogic-ai
slug: groundlogic-ai-domain-security
source_filename: groundlogic-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: groundlogic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:58:31 2027 GMT\n  hsts: false\ndomains:\n- domain: groundlogic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/groundlogic-ai/security/groundlogic-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Development
- Services
- Open Source
- Automation
- Company
---
