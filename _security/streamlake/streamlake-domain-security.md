---
api_specs:
- filename: streamlake-gateway-api-openapi.yml
  format: yaml
  label: StreamLake Gateway API
  slug: streamlake-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlake/openapi/streamlake-gateway-api-openapi.yml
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
  domain: streamlake.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 03:32:45 2027 GMT
  host: streamlake.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun  6 07:23:46 2027 GMT
  host: vanchin.streamlake.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StreamLake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StreamLake, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: StreamLake
provider_slug: streamlake
slug: streamlake-domain-security
source_filename: streamlake-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: streamlake.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 22 03:32:45 2027 GMT\n  hsts: false\n- host: vanchin.streamlake.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 07:23:46 2027 GMT\n  hsts: false\ndomains:\n- domain: streamlake.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streamlake/security/streamlake-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Artificial Intelligence
- LLM
- Model Inference
- Chat Completions
- AI Coding
- Kuaishou
---
