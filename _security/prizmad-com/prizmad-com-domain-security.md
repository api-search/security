---
api_specs:
- filename: prizmad-com-avatars-api-openapi.yml
  format: yaml
  label: Prizmad Avatars API
  slug: prizmad-com-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-avatars-api-openapi.yml
- filename: prizmad-com-templates-api-openapi.yml
  format: yaml
  label: Prizmad Templates API
  slug: prizmad-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-templates-api-openapi.yml
- filename: prizmad-com-upload-api-openapi.yml
  format: yaml
  label: Prizmad Upload API
  slug: prizmad-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-upload-api-openapi.yml
- filename: prizmad-com-videos-api-openapi.yml
  format: yaml
  label: Prizmad Videos API
  slug: prizmad-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prizmad.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  7 06:11:37 2027 GMT
  host: prizmad.com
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
name: Prizmad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prizmad, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prizmad
provider_slug: prizmad-com
slug: prizmad-com-domain-security
source_filename: prizmad-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prizmad.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:11:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prizmad.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prizmad-com/security/prizmad-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Ads
- E-Commerce
- Marketing
- Automation
---
