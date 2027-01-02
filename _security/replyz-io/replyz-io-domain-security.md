---
api_specs:
- filename: replyz-io-account-api-openapi.yml
  format: yaml
  label: Replyz Account API
  slug: replyz-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-account-api-openapi.yml
- filename: replyz-io-events-api-openapi.yml
  format: yaml
  label: Replyz Events API
  slug: replyz-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-events-api-openapi.yml
- filename: replyz-io-extraction-api-openapi.yml
  format: yaml
  label: Replyz Extraction API
  slug: replyz-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-extraction-api-openapi.yml
- filename: replyz-io-health-api-openapi.yml
  format: yaml
  label: Replyz Health API
  slug: replyz-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-health-api-openapi.yml
- filename: replyz-io-inboxes-api-openapi.yml
  format: yaml
  label: Replyz Inboxes API
  slug: replyz-io-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-inboxes-api-openapi.yml
- filename: replyz-io-messages-api-openapi.yml
  format: yaml
  label: Replyz Messages API
  slug: replyz-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-messages-api-openapi.yml
- filename: replyz-io-replies-api-openapi.yml
  format: yaml
  label: Replyz Replies API
  slug: replyz-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-replies-api-openapi.yml
- filename: replyz-io-signup-api-openapi.yml
  format: yaml
  label: Replyz Signup API
  slug: replyz-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-signup-api-openapi.yml
- filename: replyz-io-threads-api-openapi.yml
  format: yaml
  label: Replyz Threads API
  slug: replyz-io-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-threads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: replyz.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 13:07:49 2027 GMT
  host: replyz.io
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
name: Replyz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Replyz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Replyz
provider_slug: replyz-io
slug: replyz-io-domain-security
source_filename: replyz-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: replyz.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:07:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: replyz.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/replyz-io/security/replyz-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- AI
- Platform
- Inbox
- Privacy
---
