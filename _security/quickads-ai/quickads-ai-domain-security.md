---
api_specs:
- filename: quickads-ai-public-docs-openapi.yml
  format: yaml
  label: QuickAds Public Documentation API
  slug: public-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickads-ai/openapi/quickads-ai-public-docs-openapi.yml
- filename: quickads-ai-public-offers-openapi.yml
  format: yaml
  label: QuickAds Public Software-Plan Catalogue API
  slug: public-software-plan-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickads-ai/openapi/quickads-ai-public-offers-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quickads.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Jan 28 07:25:54 2027 GMT
  host: quickads.ai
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
name: QuickAds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuickAds, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QuickAds
provider_slug: quickads-ai
slug: quickads-ai-domain-security
source_filename: quickads-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quickads.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:25:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quickads.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quickads-ai/security/quickads-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Ad Creative
- Generative AI
- Marketing
- MCP
- Video
- Ad Library
---
