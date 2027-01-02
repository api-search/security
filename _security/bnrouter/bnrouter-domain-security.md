---
api_specs:
- filename: bnrouter-images-api-openapi.yml
  format: yaml
  label: bnrouter Images API
  slug: bnrouter-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnrouter/openapi/bnrouter-images-api-openapi.yml
- filename: bnrouter-chat-completions-api-openapi.yml
  format: yaml
  label: bnrouter Chat Completions API
  slug: bnrouter-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnrouter/openapi/bnrouter-chat-completions-api-openapi.yml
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
  domain: bnrouter.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 18:00:04 2027 GMT
  host: www.bnrouter.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: bnrouter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for bnrouter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: bnrouter
provider_slug: bnrouter
slug: bnrouter-domain-security
source_filename: bnrouter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bnrouter.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:00:04 2027 GMT\n  hsts: false\ndomains:\n- domain: bnrouter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bnrouter/security/bnrouter-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Gateways
- Multi-Model
- OpenAI-Compatible
- Developer Tools
---
