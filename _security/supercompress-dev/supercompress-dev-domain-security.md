---
api_specs:
- filename: supercompress-dev-openapi-generated.yml
  format: yaml
  label: supercompress-dev API
  slug: supercompress-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercompress-dev/openapi/_ae-authored/supercompress-dev-openapi-generated.yml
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
  domain: supercompress.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 17:25:58 2027 GMT
  host: www.supercompress.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 17:25:58 2027 GMT
  host: docs.supercompress.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 09:48:06 2027 GMT
  host: supercompress.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: supercompress-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for supercompress-dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: supercompress-dev
provider_slug: supercompress-dev
slug: supercompress-dev-domain-security
source_filename: supercompress-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.supercompress.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:25:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.supercompress.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:25:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: supercompress.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: supercompress.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supercompress-dev/security/supercompress-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- LLM
- Compression
- Cost-Reduction
- Artificial Intelligence
- Developer Tools
---
