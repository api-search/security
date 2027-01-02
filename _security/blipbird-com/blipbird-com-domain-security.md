---
api_specs:
- filename: blipbird-com-account-api-openapi.yml
  format: yaml
  label: Blipbird Account API
  slug: blipbird-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-account-api-openapi.yml
- filename: blipbird-com-agent-sign-up-api-openapi.yml
  format: yaml
  label: Blipbird Agent sign-up API
  slug: blipbird-com-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-agent-sign-up-api-openapi.yml
- filename: blipbird-com-x-api-openapi.yml
  format: yaml
  label: Blipbird X API
  slug: blipbird-com-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-x-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blipbird.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 03:24:53 2027 GMT
  host: blipbird.com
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
name: Blipbird Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blipbird, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Blipbird
provider_slug: blipbird-com
slug: blipbird-com-domain-security
source_filename: blipbird-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blipbird.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:24:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blipbird.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blipbird-com/security/blipbird-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Social Media
- X
- Search
- Free Tier
---
