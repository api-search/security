---
api_specs:
- filename: viber-account-api-openapi.yml
  format: yaml
  label: Rakuten Viber Account API
  slug: viber-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viber/openapi/viber-account-api-openapi.yml
- filename: viber-messages-api-openapi.yml
  format: yaml
  label: Rakuten Viber Messages API
  slug: viber-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viber/openapi/viber-messages-api-openapi.yml
- filename: viber-users-api-openapi.yml
  format: yaml
  label: Rakuten Viber Users API
  slug: viber-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viber/openapi/viber-users-api-openapi.yml
- filename: viber-webhooks-api-openapi.yml
  format: yaml
  label: Rakuten Viber Webhooks API
  slug: viber-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viber/openapi/viber-webhooks-api-openapi.yml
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
  domain: viber.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - stripe
hosts:
- cert_expires: Jun 24 06:25:45 2027 GMT
  host: www.viber.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 24 06:25:45 2027 GMT
  host: developers.viber.com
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
  tls_version: TLSv1.3
- cert_expires: Jun 24 06:25:45 2027 GMT
  host: chatapi.viber.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rakuten Viber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rakuten Viber, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rakuten Viber
provider_slug: viber
slug: viber-domain-security
source_filename: viber-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.viber.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 06:25:45 2027 GMT\n  hsts: false\n- host: developers.viber.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 06:25:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: chatapi.viber.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 06:25:45 2027 GMT\n  hsts: null\ndomains:\n- domain: viber.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - stripe\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/viber/security/viber-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Messaging
- Chatbots
- Communications
---
