---
api_specs:
- filename: unifonic-call-management-and-status-api-openapi.yml
  format: yaml
  label: Unifonic Call Management and Status API
  slug: unifonic-call-management-and-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unifonic/openapi/unifonic-call-management-and-status-api-openapi.yml
- filename: unifonic-call-queue-management-api-openapi.yml
  format: yaml
  label: Unifonic Call Queue Management API
  slug: unifonic-call-queue-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unifonic/openapi/unifonic-call-queue-management-api-openapi.yml
- filename: unifonic-number-masking-api-openapi.yml
  format: yaml
  label: Unifonic Number Masking API
  slug: unifonic-number-masking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unifonic/openapi/unifonic-number-masking-api-openapi.yml
- filename: unifonic-rest-api-openapi.yml
  format: yaml
  label: Unifonic Rest API
  slug: unifonic-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unifonic/openapi/unifonic-rest-api-openapi.yml
- filename: unifonic-verifications-api-openapi.yml
  format: yaml
  label: Unifonic Verifications API
  slug: unifonic-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unifonic/openapi/unifonic-verifications-api-openapi.yml
- filename: unifonic-webhooks-api-openapi.yml
  format: yaml
  label: Unifonic Webhooks API
  slug: unifonic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unifonic/openapi/unifonic-webhooks-api-openapi.yml
- filename: unifonic-wrapper-api-openapi.yml
  format: yaml
  label: Unifonic Wrapper API
  slug: unifonic-wrapper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unifonic/openapi/unifonic-wrapper-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: unifonic.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 23 00:51:17 2027 GMT
  host: www.unifonic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 21:50:39 2027 GMT
  host: docs.unifonic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Feb  7 22:51:42 2027 GMT
  host: apis.unifonic.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unifonic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unifonic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Unifonic
provider_slug: unifonic
slug: unifonic-domain-security
source_filename: unifonic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unifonic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:51:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.unifonic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 27 21:50:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apis.unifonic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 22:51:42 2027 GMT\n  hsts: null\ndomains:\n- domain: unifonic.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unifonic/security/unifonic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Enterprise
- CPaaS
- Messaging
- SMS
- WhatsApp
- Voice
- Push Notifications
- OTP
- Customer Engagement
- Saudi Arabia
- MENA
---
