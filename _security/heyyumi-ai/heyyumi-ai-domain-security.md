---
api_specs:
- filename: heyyumi-ai-categories-api-openapi.yml
  format: yaml
  label: Heyyumi AI Categories API
  slug: heyyumi-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-categories-api-openapi.yml
- filename: heyyumi-ai-live-status-api-openapi.yml
  format: yaml
  label: Heyyumi AI Live Status API
  slug: heyyumi-ai-live-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-live-status-api-openapi.yml
- filename: heyyumi-ai-meta-api-openapi.yml
  format: yaml
  label: Heyyumi AI Meta API
  slug: heyyumi-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-meta-api-openapi.yml
- filename: heyyumi-ai-places-api-openapi.yml
  format: yaml
  label: Heyyumi AI Places API
  slug: heyyumi-ai-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-places-api-openapi.yml
- filename: heyyumi-ai-regions-api-openapi.yml
  format: yaml
  label: Heyyumi AI Regions API
  slug: heyyumi-ai-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-regions-api-openapi.yml
- filename: heyyumi-ai-reservations-api-openapi.yml
  format: yaml
  label: Heyyumi AI Reservations API
  slug: heyyumi-ai-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-reservations-api-openapi.yml
- filename: heyyumi-ai-stats-api-openapi.yml
  format: yaml
  label: Heyyumi AI Stats API
  slug: heyyumi-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heyyumi.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 16:41:18 2027 GMT
  host: heyyumi.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 16:41:18 2027 GMT
  host: api.heyyumi.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Heyyumi AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heyyumi AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Heyyumi AI
provider_slug: heyyumi-ai
slug: heyyumi-ai-domain-security
source_filename: heyyumi-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heyyumi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:41:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.heyyumi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:41:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: heyyumi.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heyyumi-ai/security/heyyumi-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
