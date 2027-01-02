---
api_specs:
- filename: weirapp-io-account-api-openapi.yml
  format: yaml
  label: weirapp-io Account API
  slug: weirapp-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weirapp-io/openapi/weirapp-io-account-api-openapi.yml
- filename: weirapp-io-monitors-api-openapi.yml
  format: yaml
  label: weirapp-io Monitors API
  slug: weirapp-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weirapp-io/openapi/weirapp-io-monitors-api-openapi.yml
- filename: weirapp-io-reddit-api-openapi.yml
  format: yaml
  label: weirapp-io Reddit API
  slug: weirapp-io-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weirapp-io/openapi/weirapp-io-reddit-api-openapi.yml
- filename: weirapp-io-system-api-openapi.yml
  format: yaml
  label: weirapp-io System API
  slug: weirapp-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weirapp-io/openapi/weirapp-io-system-api-openapi.yml
- filename: weirapp-io-webhooks-api-openapi.yml
  format: yaml
  label: weirapp-io Webhooks API
  slug: weirapp-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weirapp-io/openapi/weirapp-io-webhooks-api-openapi.yml
- filename: weirapp-io-x-api-openapi.yml
  format: yaml
  label: weirapp-io X API
  slug: weirapp-io-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weirapp-io/openapi/weirapp-io-x-api-openapi.yml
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
  domain: weirapp.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 02:39:45 2027 GMT
  host: weirapp.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 11:39:45 2027 GMT
  host: api.weirapp.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: weirapp-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for weirapp-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: weirapp-io
provider_slug: weirapp-io
slug: weirapp-io-domain-security
source_filename: weirapp-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weirapp.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 02:39:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.weirapp.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:39:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: weirapp.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weirapp-io/security/weirapp-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Social Media
- MCP
---
