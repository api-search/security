---
api_specs:
- filename: fashn-account-api-openapi.yml
  format: yaml
  label: FASHN AI Account API
  slug: fashn-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fashn/openapi/fashn-account-api-openapi.yml
- filename: fashn-agent-api-openapi.yml
  format: yaml
  label: FASHN AI Agent API
  slug: fashn-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fashn/openapi/fashn-agent-api-openapi.yml
- filename: fashn-predictions-api-openapi.yml
  format: yaml
  label: FASHN AI Predictions API
  slug: fashn-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fashn/openapi/fashn-predictions-api-openapi.yml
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
  dnssec_validated: false
  domain: fashn.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 12:01:55 2027 GMT
  host: fashn.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 00:48:38 2027 GMT
  host: api.fashn.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FASHN AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FASHN AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FASHN AI
provider_slug: fashn
slug: fashn-domain-security
source_filename: fashn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fashn.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fashn.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:48:38 2027 GMT\n  hsts: null\ndomains:\n- domain: fashn.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fashn/security/fashn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Clothing
- Fashion
- Virtual Try-On
- Generative AI
---
