---
api_specs:
- filename: wbiztool-com-account-api-openapi.yml
  format: yaml
  label: wbiztool-com Account API
  slug: wbiztool-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wbiztool-com/openapi/wbiztool-com-account-api-openapi.yml
- filename: wbiztool-com-media-api-openapi.yml
  format: yaml
  label: wbiztool-com Media API
  slug: wbiztool-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wbiztool-com/openapi/wbiztool-com-media-api-openapi.yml
- filename: wbiztool-com-messages-api-openapi.yml
  format: yaml
  label: wbiztool-com Messages API
  slug: wbiztool-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wbiztool-com/openapi/wbiztool-com-messages-api-openapi.yml
- filename: wbiztool-com-number-verification-api-openapi.yml
  format: yaml
  label: wbiztool-com Number verification API
  slug: wbiztool-com-number-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wbiztool-com/openapi/wbiztool-com-number-verification-api-openapi.yml
- filename: wbiztool-com-reminders-api-openapi.yml
  format: yaml
  label: wbiztool-com Reminders API
  slug: wbiztool-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wbiztool-com/openapi/wbiztool-com-reminders-api-openapi.yml
- filename: wbiztool-com-whatsapp-numbers-api-openapi.yml
  format: yaml
  label: wbiztool-com WhatsApp numbers API
  slug: wbiztool-com-whatsapp-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wbiztool-com/openapi/wbiztool-com-whatsapp-numbers-api-openapi.yml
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
  domain: wbiztool.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb 15 10:37:53 2027 GMT
  host: wbiztool.com
  hsts: true
  hsts_max_age: 15552000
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
name: wbiztool-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wbiztool-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: wbiztool-com
provider_slug: wbiztool-com
slug: wbiztool-com-domain-security
source_filename: wbiztool-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wbiztool.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:37:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: wbiztool.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wbiztool-com/security/wbiztool-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- WhatsApp
- Messaging
- Automation
- Business
---
