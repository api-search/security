---
api_specs:
- filename: scribe-handwritten-v0-endpoints-api-openapi.yml
  format: yaml
  label: Scribe Handwritten v0 Endpoints API
  slug: scribe-handwritten-v0-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-handwritten/openapi/scribe-handwritten-v0-endpoints-api-openapi.yml
- filename: scribe-handwritten-v1-endpoints-api-openapi.yml
  format: yaml
  label: Scribe Handwritten v1 Endpoints API
  slug: scribe-handwritten-v1-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-handwritten/openapi/scribe-handwritten-v1-endpoints-api-openapi.yml
- filename: scribe-handwritten-wallet-api-openapi.yml
  format: yaml
  label: Scribe Handwritten Wallet API
  slug: scribe-handwritten-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-handwritten/openapi/scribe-handwritten-wallet-api-openapi.yml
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
  domain: scribenurture.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 05:46:18 2027 GMT
  host: scribenurture.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 22:53:52 2027 GMT
  host: staging.scribenurture.com
  hsts: false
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
name: Scribe Handwritten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scribe Handwritten, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Scribe Handwritten
provider_slug: scribe-handwritten
slug: scribe-handwritten-domain-security
source_filename: scribe-handwritten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scribenurture.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:46:18 2027 GMT\n  hsts: false\n- host: staging.scribenurture.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:53:52 2027 GMT\n  hsts: false\ndomains:\n- domain: scribenurture.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scribe-handwritten/security/scribe-handwritten-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Handwriting
- Digital
- Collaboration
- Productivity
---
