---
api_specs:
- filename: textmagic-bulk-api-openapi.yml
  format: yaml
  label: Textmagic Bulk API
  slug: textmagic-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-bulk-api-openapi.yml
- filename: textmagic-chats-api-openapi.yml
  format: yaml
  label: Textmagic Chats API
  slug: textmagic-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-chats-api-openapi.yml
- filename: textmagic-contacts-api-openapi.yml
  format: yaml
  label: Textmagic Contacts API
  slug: textmagic-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-contacts-api-openapi.yml
- filename: textmagic-lists-api-openapi.yml
  format: yaml
  label: Textmagic Lists API
  slug: textmagic-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-lists-api-openapi.yml
- filename: textmagic-messages-api-openapi.yml
  format: yaml
  label: Textmagic Messages API
  slug: textmagic-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-messages-api-openapi.yml
- filename: textmagic-numbers-api-openapi.yml
  format: yaml
  label: Textmagic Numbers API
  slug: textmagic-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-numbers-api-openapi.yml
- filename: textmagic-replies-api-openapi.yml
  format: yaml
  label: Textmagic Replies API
  slug: textmagic-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-replies-api-openapi.yml
- filename: textmagic-schedules-api-openapi.yml
  format: yaml
  label: Textmagic Schedules API
  slug: textmagic-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-schedules-api-openapi.yml
- filename: textmagic-sender-ids-api-openapi.yml
  format: yaml
  label: Textmagic Sender IDs API
  slug: textmagic-sender-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-sender-ids-api-openapi.yml
- filename: textmagic-stats-api-openapi.yml
  format: yaml
  label: Textmagic Stats API
  slug: textmagic-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-stats-api-openapi.yml
- filename: textmagic-templates-api-openapi.yml
  format: yaml
  label: Textmagic Templates API
  slug: textmagic-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textmagic/openapi/textmagic-templates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "starfieldtech.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: textmagic.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jun 11 14:47:28 2027 GMT
  host: www.textmagic.com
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
- cert_expires: Jun 11 14:47:28 2027 GMT
  host: docs.textmagic.com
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
- cert_expires: Jun 11 14:47:28 2027 GMT
  host: rest.textmagic.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Textmagic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Textmagic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Textmagic
provider_slug: textmagic
slug: textmagic-domain-security
source_filename: textmagic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.textmagic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 14:47:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.textmagic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 14:47:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rest.textmagic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 14:47:28 2027 GMT\n  hsts: null\ndomains:\n- domain: textmagic.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"starfieldtech.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/textmagic/security/textmagic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SMS
- Text Messaging
- Messaging
- Communications
- CPaaS
---
