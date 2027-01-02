---
api_specs:
- filename: simplefunctions-dev-openapi-generated.yml
  format: yaml
  label: simplefunctions-dev API
  slug: simplefunctions-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplefunctions-dev/openapi/_ae-authored/simplefunctions-dev-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simplefunctions.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 10:22:38 2027 GMT
  host: simplefunctions.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:11:54 2027 GMT
  host: docs.simplefunctions.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  1 10:22:38 2027 GMT
  host: data.simplefunctions.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: simplefunctions-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for simplefunctions-dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: simplefunctions-dev
provider_slug: simplefunctions-dev
slug: simplefunctions-dev-domain-security
source_filename: simplefunctions-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simplefunctions.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:22:38 2027 GMT\n  hsts: null\n- host: docs.simplefunctions.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:11:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: data.simplefunctions.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:22:38 2027 GMT\n  hsts: null\ndomains:\n- domain: simplefunctions.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplefunctions-dev/security/simplefunctions-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
