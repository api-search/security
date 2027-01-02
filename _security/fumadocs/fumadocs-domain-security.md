---
api_specs:
- filename: fumadocs-proxy-api-openapi.yml
  format: yaml
  label: Fumadocs Proxy API
  slug: fumadocs-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fumadocs/openapi/fumadocs-proxy-api-openapi.yml
- filename: fumadocs-search-api-openapi.yml
  format: yaml
  label: Fumadocs Search API
  slug: fumadocs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fumadocs/openapi/fumadocs-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fumadocs.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 16:36:45 2027 GMT
  host: fumadocs.dev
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
name: Fumadocs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fumadocs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fumadocs
provider_slug: fumadocs
slug: fumadocs-domain-security
source_filename: fumadocs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fumadocs.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:36:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fumadocs.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fumadocs/security/fumadocs-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Documentation
- Framework
- Next.js
- React
---
