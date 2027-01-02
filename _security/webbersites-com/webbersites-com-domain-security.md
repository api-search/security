---
api_specs:
- filename: webbersites-com-api-openapi.json
  format: json
  label: WebberSites x402 Data API API
  slug: webbersites-x402-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webbersites-com/openapi/_original/webbersites-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: webbersites.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- cert_expires: Jan 30 11:55:01 2027 GMT
  host: webbersites.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 05:54:28 2027 GMT
  host: x402.webbersites.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 08:50:16 2027 GMT
  host: api.webbersites.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: webbersites-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for webbersites-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: webbersites-com
provider_slug: webbersites-com
slug: webbersites-com-domain-security
source_filename: webbersites-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webbersites.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:55:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: x402.webbersites.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 05:54:28 2027 GMT\n  hsts: false\n- host: api.webbersites.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 08:50:16 2027 GMT\n  hsts: false\ndomains:\n- domain: webbersites.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webbersites-com/security/webbersites-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
