---
api_specs:
- filename: abliteratedai-dev-openapi-generated.yml
  format: yaml
  label: AbliteratedAI Chat Completions API
  slug: abliteratedai-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteratedai-dev/openapi/_ae-authored/abliteratedai-dev-openapi-generated.yml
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
  domain: abliteratedai.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 18:33:54 2027 GMT
  host: abliteratedai.dev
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
- cert_expires: Feb 23 18:14:56 2027 GMT
  host: api.abliteratedai.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AbliteratedAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AbliteratedAI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AbliteratedAI
provider_slug: abliteratedai-dev
slug: abliteratedai-dev-domain-security
source_filename: abliteratedai-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abliteratedai.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:33:54 2027 GMT\n  hsts: false\n- host: api.abliteratedai.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:14:56 2027 GMT\n  hsts: false\ndomains:\n- domain: abliteratedai.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abliteratedai-dev/security/abliteratedai-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- OpenAI-Compatible
- Chat Completions
- Open-Weight
---
