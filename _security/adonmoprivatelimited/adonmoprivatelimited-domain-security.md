---
api_specs:
- filename: adonmoprivatelimited-acumen-api-openapi.yml
  format: yaml
  label: Adonmo Private Limited Acumen API
  slug: adonmoprivatelimited-acumen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adonmoprivatelimited/openapi/adonmoprivatelimited-acumen-api-openapi.yml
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
  domain: adonmo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 15:10:37 2027 GMT
  host: adonmo.com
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
- cert_expires: Jan 25 16:59:05 2027 GMT
  host: api.adonmo.com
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
name: Adonmo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adonmo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adonmo
provider_slug: adonmoprivatelimited
slug: adonmoprivatelimited-domain-security
source_filename: adonmoprivatelimited-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adonmo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:10:37 2027 GMT\n  hsts: false\n- host: api.adonmo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:59:05 2027 GMT\n  hsts: null\ndomains:\n- domain: adonmo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adonmoprivatelimited/security/adonmoprivatelimited-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Digital Out Of Home
- Digital Signage
- AdTech
- Content Management
- Marketing
- India
- Company
---
