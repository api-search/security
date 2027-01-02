---
api_specs:
- filename: subtextapi-com-account-api-openapi.yml
  format: yaml
  label: Subtext Account API
  slug: subtextapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-account-api-openapi.yml
- filename: subtextapi-com-batch-api-openapi.yml
  format: yaml
  label: Subtext Batch API
  slug: subtextapi-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-batch-api-openapi.yml
- filename: subtextapi-com-comments-api-openapi.yml
  format: yaml
  label: Subtext Comments API
  slug: subtextapi-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-comments-api-openapi.yml
- filename: subtextapi-com-device-login-api-openapi.yml
  format: yaml
  label: Subtext Device login API
  slug: subtextapi-com-device-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-device-login-api-openapi.yml
- filename: subtextapi-com-discovery-api-openapi.yml
  format: yaml
  label: Subtext Discovery API
  slug: subtextapi-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-discovery-api-openapi.yml
- filename: subtextapi-com-sign-up-for-agents-api-openapi.yml
  format: yaml
  label: Subtext Sign-up for agents API
  slug: subtextapi-com-sign-up-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-sign-up-for-agents-api-openapi.yml
- filename: subtextapi-com-social-transcripts-api-openapi.yml
  format: yaml
  label: Subtext Social Transcripts API
  slug: subtextapi-com-social-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-social-transcripts-api-openapi.yml
- filename: subtextapi-com-transcripts-api-openapi.yml
  format: yaml
  label: Subtext Transcripts API
  slug: subtextapi-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-transcripts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: subtextapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 10:03:07 2027 GMT
  host: subtextapi.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Subtext Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subtext, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Subtext
provider_slug: subtextapi-com
slug: subtextapi-com-domain-security
source_filename: subtextapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: subtextapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:03:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: subtextapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subtextapi-com/security/subtextapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transcripts
- YouTube
- API
- Social Media
- No‑code Automation
---
