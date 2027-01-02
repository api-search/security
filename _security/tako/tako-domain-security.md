---
api_specs:
- filename: tako-agent-api-openapi.yml
  format: yaml
  label: Tako Agent API
  slug: tako-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tako/openapi/tako-agent-api-openapi.yml
- filename: tako-tako-api-openapi.yml
  format: yaml
  label: Tako API
  slug: tako-tako-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tako/openapi/tako-tako-api-openapi.yml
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
  domain: tako.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Mar  8 06:59:35 2027 GMT
  host: www.tako.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 03:40:16 2027 GMT
  host: docs.tako.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 06:59:35 2027 GMT
  host: tako.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tako Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tako, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tako
provider_slug: tako
slug: tako-domain-security
source_filename: tako-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tako.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:59:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tako.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 03:40:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: tako.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:59:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tako.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tako/security/tako-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Data
- Search
- Answer Engine
- Financial Data
- Knowledge Graph
- Agents
- MCP
- Data Visualization
---
