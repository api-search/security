---
api_specs:
- filename: tempmailgrab-byod-api-openapi.yml
  format: yaml
  label: TempMailGrab API Byod API
  slug: tempmailgrab-byod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailgrab/openapi/tempmailgrab-byod-api-openapi.yml
- filename: tempmailgrab-inbox-api-openapi.yml
  format: yaml
  label: TempMailGrab API Inbox API
  slug: tempmailgrab-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailgrab/openapi/tempmailgrab-inbox-api-openapi.yml
- filename: tempmailgrab-messages-api-openapi.yml
  format: yaml
  label: TempMailGrab API Messages API
  slug: tempmailgrab-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailgrab/openapi/tempmailgrab-messages-api-openapi.yml
- filename: tempmailgrab-tempmailgrab-api-api-openapi.yml
  format: yaml
  label: TempMailGrab API TempMailGrab API
  slug: tempmailgrab-tempmailgrab-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailgrab/openapi/tempmailgrab-tempmailgrab-api-api-openapi.yml
- filename: tempmailgrab-webhooks-api-openapi.yml
  format: yaml
  label: TempMailGrab API Webhooks API
  slug: tempmailgrab-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailgrab/openapi/tempmailgrab-webhooks-api-openapi.yml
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
  domain: tempmailgrab.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 22:27:51 2027 GMT
  host: www.tempmailgrab.com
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
- cert_expires: Feb  8 23:07:17 2027 GMT
  host: tempmailgrab.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TempMailGrab API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TempMailGrab API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TempMailGrab API
provider_slug: tempmailgrab
slug: tempmailgrab-domain-security
source_filename: tempmailgrab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tempmailgrab.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:27:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tempmailgrab.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:07:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tempmailgrab.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tempmailgrab/security/tempmailgrab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Temporary Email
- Disposable Email
- OTP
- Webhook
- QA
- Testing
- Playwright
- Cypress
- Developer Tools
- Email Testing
- CI
---
