---
api_specs:
- filename: maliangwriter-com-account-api-openapi.yml
  format: yaml
  label: Maliang Writer De-AI API Account API
  slug: maliangwriter-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maliangwriter-com/openapi/maliangwriter-com-account-api-openapi.yml
- filename: maliangwriter-com-de-ai-api-openapi.yml
  format: yaml
  label: Maliang Writer De-AI API De AI API
  slug: maliangwriter-com-de-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maliangwriter-com/openapi/maliangwriter-com-de-ai-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: maliangwriter.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 23:12:39 2027 GMT
  host: maliangwriter.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Maliang Writer De-AI API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maliang Writer De-AI API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Maliang Writer De-AI API
provider_slug: maliangwriter-com
slug: maliangwriter-com-domain-security
source_filename: maliangwriter-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maliangwriter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:12:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: maliangwriter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maliangwriter-com/security/maliangwriter-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Writing
- De-AI
- Long-form
- Fiction
---
