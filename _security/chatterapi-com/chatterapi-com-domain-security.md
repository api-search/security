---
api_specs:
- filename: chatterapi-com-account-api-openapi.yml
  format: yaml
  label: chatterapi-com Account API
  slug: chatterapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatterapi-com/openapi/chatterapi-com-account-api-openapi.yml
- filename: chatterapi-com-everywhere-api-openapi.yml
  format: yaml
  label: chatterapi-com Everywhere API
  slug: chatterapi-com-everywhere-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatterapi-com/openapi/chatterapi-com-everywhere-api-openapi.yml
- filename: chatterapi-com-reddit-api-openapi.yml
  format: yaml
  label: chatterapi-com Reddit API
  slug: chatterapi-com-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatterapi-com/openapi/chatterapi-com-reddit-api-openapi.yml
- filename: chatterapi-com-x-api-openapi.yml
  format: yaml
  label: chatterapi-com X API
  slug: chatterapi-com-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatterapi-com/openapi/chatterapi-com-x-api-openapi.yml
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
  domain: chatterapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 19:29:30 2027 GMT
  host: chatterapi.com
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
name: chatterapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for chatterapi-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: chatterapi-com
provider_slug: chatterapi-com
slug: chatterapi-com-domain-security
source_filename: chatterapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chatterapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 19:29:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chatterapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chatterapi-com/security/chatterapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Reddit
- X
- Data
- MCP
---
