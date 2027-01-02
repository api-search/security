---
api_specs:
- filename: wafer-openapi-generated.yml
  format: yaml
  label: Wafer Serverless API
  slug: wafer-serverless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wafer/openapi/_ae-authored/wafer-openapi-generated.yml
- filename: wafer-openapi-generated.yml
  format: yaml
  label: Wafer Account API
  slug: wafer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wafer/openapi/_ae-authored/wafer-openapi-generated.yml
- filename: wafer-openapi-generated.yml
  format: yaml
  label: Wafer Pricing API
  slug: wafer-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wafer/openapi/_ae-authored/wafer-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wafer.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 17 23:19:30 2027 GMT
  host: www.wafer.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wafer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wafer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Wafer
provider_slug: wafer
slug: wafer-domain-security
source_filename: wafer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wafer.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:19:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wafer.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wafer/security/wafer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- OpenAI-Compatible
- Anthropic Compatible
- Open Models
- GPU
- Serverless
---
