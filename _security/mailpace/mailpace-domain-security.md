---
api_specs:
- filename: mailpace-api-tokens-api-openapi.yml
  format: yaml
  label: MailPace API Tokens API
  slug: mailpace-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailpace/openapi/mailpace-api-tokens-api-openapi.yml
- filename: mailpace-domains-api-openapi.yml
  format: yaml
  label: MailPace Domains API
  slug: mailpace-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailpace/openapi/mailpace-domains-api-openapi.yml
- filename: mailpace-send-api-openapi.yml
  format: yaml
  label: MailPace Send API
  slug: mailpace-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailpace/openapi/mailpace-send-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mailpace.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 00:33:59 2027 GMT
  host: mailpace.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 00:23:42 2027 GMT
  host: docs.mailpace.com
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
- cert_expires: Feb  1 04:52:34 2027 GMT
  host: app.mailpace.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MailPace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MailPace, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MailPace
provider_slug: mailpace
slug: mailpace-domain-security
source_filename: mailpace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailpace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:33:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mailpace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:23:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.mailpace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:52:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mailpace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailpace/security/mailpace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Transactional Email
- Messaging
- SMTP
- Privacy
---
