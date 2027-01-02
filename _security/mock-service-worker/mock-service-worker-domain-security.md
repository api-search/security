---
api_specs:
- filename: mock-service-worker-openapi-generated.yml
  format: yaml
  label: Mock Service Worker API
  slug: mock-service-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mock-service-worker/openapi/_ae-authored/mock-service-worker-openapi-generated.yml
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
  domain: mswjs.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 22 16:33:37 2027 GMT
  host: mswjs.io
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
name: Mock Service Worker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mock Service Worker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Mock Service Worker
provider_slug: mock-service-worker
slug: mock-service-worker-domain-security
source_filename: mock-service-worker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mswjs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:33:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mswjs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mock-service-worker/security/mock-service-worker-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- API Mocking
- GraphQL
- HTTP
- Mock Servers
- Mocking
- Service Worker
- Testing
- WebSocket
---
