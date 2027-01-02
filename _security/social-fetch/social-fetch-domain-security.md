---
api_specs:
- filename: social-fetch-openapi.json
  format: json
  label: Social Fetch API
  slug: social-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/social-fetch/openapi/social-fetch-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: socialfetch.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  6 05:41:34 2027 GMT
  host: www.socialfetch.dev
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
name: Social Fetch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Social Fetch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Social Fetch
provider_slug: social-fetch
slug: social-fetch-domain-security
source_filename: social-fetch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.socialfetch.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 05:41:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: socialfetch.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/social-fetch/security/social-fetch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Social Media
- Web Scraping
- Data
- Social Listening
- Creators
- Transcripts
- Search
- Monitoring
- MCP
- x402
---
