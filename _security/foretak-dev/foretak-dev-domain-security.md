---
api_specs:
- filename: foretak-dev-companies-api-openapi.yml
  format: yaml
  label: Foretak.dev Companies API
  slug: foretak-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foretak-dev/openapi/foretak-dev-companies-api-openapi.yml
- filename: foretak-dev-meta-api-openapi.yml
  format: yaml
  label: Foretak.dev Meta API
  slug: foretak-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foretak-dev/openapi/foretak-dev-meta-api-openapi.yml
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
  domain: foretak.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 16:16:08 2027 GMT
  host: foretak.dev
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 09:49:58 2027 GMT
  host: api.foretak.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Foretak.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foretak.dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Foretak.dev
provider_slug: foretak-dev
slug: foretak-dev-domain-security
source_filename: foretak-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foretak.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:16:08 2027 GMT\n  hsts: null\n- host: api.foretak.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:49:58 2027 GMT\n  hsts: null\ndomains:\n- domain: foretak.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foretak-dev/security/foretak-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Registry
- Norway
- United Kingdom
- Sweden
---
