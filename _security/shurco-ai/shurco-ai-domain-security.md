---
api_specs:
- filename: shurco-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Alexey Shurov Llms.txt API
  slug: shurco-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shurco-ai/openapi/shurco-ai-llms-txt-api-openapi.yml
- filename: shurco-ai-site-index-json-api-openapi.yml
  format: yaml
  label: Alexey Shurov Site Index.json API
  slug: shurco-ai-site-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shurco-ai/openapi/shurco-ai-site-index-json-api-openapi.yml
- filename: shurco-ai-tools-api-openapi.yml
  format: yaml
  label: Alexey Shurov Tools API
  slug: shurco-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shurco-ai/openapi/shurco-ai-tools-api-openapi.yml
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
  domain: shurco.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 15:30:48 2027 GMT
  host: shurco.ai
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
name: Alexey Shurov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alexey Shurov, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Alexey Shurov
provider_slug: shurco-ai
slug: shurco-ai-domain-security
source_filename: shurco-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shurco.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:30:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shurco.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shurco-ai/security/shurco-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automation
- Consulting
- Production
- London
---
