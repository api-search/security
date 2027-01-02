---
api_specs:
- filename: wati-contacts-api-openapi.yml
  format: yaml
  label: WATI Contacts API
  slug: wati-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wati/openapi/wati-contacts-api-openapi.yml
- filename: wati-messages-api-openapi.yml
  format: yaml
  label: WATI Messages API
  slug: wati-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wati/openapi/wati-messages-api-openapi.yml
- filename: wati-templates-api-openapi.yml
  format: yaml
  label: WATI Templates API
  slug: wati-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wati/openapi/wati-templates-api-openapi.yml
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
  dnssec_validated: true
  domain: wati.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Feb 19 02:08:51 2027 GMT
  host: www.wati.io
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
- cert_expires: Jan 24 02:44:48 2027 GMT
  host: docs.wati.io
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
- cert_expires: Feb 14 02:37:44 2027 GMT
  host: live-mt-server.wati.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WATI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WATI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: WATI
provider_slug: wati
slug: wati-domain-security
source_filename: wati-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wati.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:08:51 2027 GMT\n  hsts: false\n- host: docs.wati.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 02:44:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: live-mt-server.wati.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:37:44 2027 GMT\n  hsts: false\ndomains:\n- domain: wati.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  -\
  \ google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wati/security/wati-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- WhatsApp
- Messaging
- Customer Engagement
- Chatbots
- Business Communication
- CRM
---
