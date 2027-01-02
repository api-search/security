---
api_specs:
- filename: finlight-articles-api-openapi.yml
  format: yaml
  label: Finlight Articles API
  slug: finlight-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finlight/openapi/finlight-articles-api-openapi.yml
- filename: finlight-sources-api-openapi.yml
  format: yaml
  label: Finlight Sources API
  slug: finlight-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finlight/openapi/finlight-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: finlight.me
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 29 07:06:05 2027 GMT
  host: www.finlight.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 07:06:05 2027 GMT
  host: finlight.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 07:06:05 2027 GMT
  host: api.finlight.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Finlight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finlight, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Finlight
provider_slug: finlight
slug: finlight-domain-security
source_filename: finlight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.finlight.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 07:06:05 2027 GMT\n  hsts: false\n- host: finlight.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 07:06:05 2027 GMT\n  hsts: false\n- host: api.finlight.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 07:06:05 2027 GMT\n  hsts: null\ndomains:\n- domain: finlight.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finlight/security/finlight-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Financial News
- Sentiment Analysis
- Market Data
- Stocks
- Currency
- Commodities
- Real-Time
- Webhook
- WebSocket
---
