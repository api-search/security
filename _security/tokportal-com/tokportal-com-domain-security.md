---
api_specs:
- filename: tokportal-com-account-configuration-api-openapi.yml
  format: yaml
  label: TokPortal Account Configuration API
  slug: tokportal-com-account-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-account-configuration-api-openapi.yml
- filename: tokportal-com-accounts-api-openapi.yml
  format: yaml
  label: TokPortal Accounts API
  slug: tokportal-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-accounts-api-openapi.yml
- filename: tokportal-com-ai-api-openapi.yml
  format: yaml
  label: TokPortal AI API
  slug: tokportal-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-ai-api-openapi.yml
- filename: tokportal-com-analytics-api-openapi.yml
  format: yaml
  label: TokPortal Analytics API
  slug: tokportal-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-analytics-api-openapi.yml
- filename: tokportal-com-bundles-api-openapi.yml
  format: yaml
  label: TokPortal Bundles API
  slug: tokportal-com-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-bundles-api-openapi.yml
- filename: tokportal-com-comments-api-openapi.yml
  format: yaml
  label: TokPortal Comments API
  slug: tokportal-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-comments-api-openapi.yml
- filename: tokportal-com-credits-api-openapi.yml
  format: yaml
  label: TokPortal Credits API
  slug: tokportal-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-credits-api-openapi.yml
- filename: tokportal-com-messages-api-openapi.yml
  format: yaml
  label: TokPortal Messages API
  slug: tokportal-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-messages-api-openapi.yml
- filename: tokportal-com-profile-api-openapi.yml
  format: yaml
  label: TokPortal Profile API
  slug: tokportal-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-profile-api-openapi.yml
- filename: tokportal-com-reference-api-openapi.yml
  format: yaml
  label: TokPortal Reference API
  slug: tokportal-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-reference-api-openapi.yml
- filename: tokportal-com-uploads-api-openapi.yml
  format: yaml
  label: TokPortal Uploads API
  slug: tokportal-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-uploads-api-openapi.yml
- filename: tokportal-com-videos-api-openapi.yml
  format: yaml
  label: TokPortal Videos API
  slug: tokportal-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-videos-api-openapi.yml
- filename: tokportal-com-warming-api-openapi.yml
  format: yaml
  label: TokPortal Warming API
  slug: tokportal-com-warming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-warming-api-openapi.yml
- filename: tokportal-com-webhooks-api-openapi.yml
  format: yaml
  label: TokPortal Webhooks API
  slug: tokportal-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokportal-com/openapi/tokportal-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tokportal.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 09:55:28 2027 GMT
  host: tokportal.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 17 04:29:03 2027 GMT
  host: developers.tokportal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:38:13 2027 GMT
  host: app.tokportal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TokPortal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TokPortal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TokPortal
provider_slug: tokportal-com
slug: tokportal-com-domain-security
source_filename: tokportal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tokportal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:55:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.tokportal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 04:29:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.tokportal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:38:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tokportal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tokportal-com/security/tokportal-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- TikTok
- Instagram
- Account Creation
- Content Publishing
- Analytics
- Social Distribution
- Workflow Integration
---
