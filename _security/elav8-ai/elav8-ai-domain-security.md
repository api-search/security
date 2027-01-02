---
api_specs:
- filename: elav8-ai-discovery-api-openapi.yml
  format: yaml
  label: ELAV8.ai Discovery API
  slug: elav8-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elav8-ai/openapi/elav8-ai-discovery-api-openapi.yml
- filename: elav8-ai-widget-runtime-api-openapi.yml
  format: yaml
  label: ELAV8.ai Widget runtime API
  slug: elav8-ai-widget-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elav8-ai/openapi/elav8-ai-widget-runtime-api-openapi.yml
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
  domain: elav8.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jun  5 04:56:29 2027 GMT
  host: elav8.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:28:24 2027 GMT
  host: fala.elav8.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ELAV8.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ELAV8.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ELAV8.ai
provider_slug: elav8-ai
slug: elav8-ai-domain-security
source_filename: elav8-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elav8.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 04:56:29 2027 GMT\n  hsts: false\n- host: fala.elav8.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:28:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elav8.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elav8-ai/security/elav8-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Voice
- Productivity
- Conversations
---
