---
api_specs:
- filename: kifly-ai-openapi-generated.yml
  format: yaml
  label: Kifly API
  slug: kifly-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kifly-ai/openapi/_ae-authored/kifly-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kifly.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 06:48:54 2027 GMT
  host: kifly.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kifly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kifly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kifly
provider_slug: kifly-ai
slug: kifly-ai-domain-security
source_filename: kifly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kifly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:48:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kifly.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kifly-ai/security/kifly-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Commerce
- Catalog Integration
- Shopify
- WooCommerce
- Agent Checkout
- Payments
- AI Agents
---
