---
api_specs:
- filename: emailit-com-api-reference-openapi-generated.yml
  format: yaml
  label: Emailit API reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailit-com/openapi/_ae-authored/emailit-com-api-reference-openapi-generated.yml
- filename: emailit-com-core-openapi-generated.yml
  format: yaml
  label: Emailit core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailit-com/openapi/_ae-authored/emailit-com-core-openapi-generated.yml
- filename: emailit-com-inbox-openapi-generated.yml
  format: yaml
  label: 'Emailit Inbox Alpha Hosted mailboxes on your domain: webmail, mail apps, calendars and c API'
  slug: inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailit-com/openapi/_ae-authored/emailit-com-inbox-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emailit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 16:00:49 2027 GMT
  host: emailit.com
  hsts: true
  hsts_max_age: 0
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
name: Emailit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emailit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Emailit
provider_slug: emailit-com
slug: emailit-com-domain-security
source_filename: emailit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emailit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 16:00:49 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: emailit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emailit-com/security/emailit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Email Service
- SMTP
- Marketing
---
