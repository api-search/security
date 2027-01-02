---
api_specs:
- filename: blujay-io-attachments-api-openapi.yml
  format: yaml
  label: Blujay Attachments API
  slug: blujay-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-attachments-api-openapi.yml
- filename: blujay-io-auth-api-openapi.yml
  format: yaml
  label: Blujay Auth API
  slug: blujay-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-auth-api-openapi.yml
- filename: blujay-io-calls-api-openapi.yml
  format: yaml
  label: Blujay Calls API
  slug: blujay-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-calls-api-openapi.yml
- filename: blujay-io-capability-api-openapi.yml
  format: yaml
  label: Blujay Capability API
  slug: blujay-io-capability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-capability-api-openapi.yml
- filename: blujay-io-chats-api-openapi.yml
  format: yaml
  label: Blujay Chats API
  slug: blujay-io-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-chats-api-openapi.yml
- filename: blujay-io-contacts-api-openapi.yml
  format: yaml
  label: Blujay Contacts API
  slug: blujay-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-contacts-api-openapi.yml
- filename: blujay-io-messages-api-openapi.yml
  format: yaml
  label: Blujay Messages API
  slug: blujay-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-messages-api-openapi.yml
- filename: blujay-io-partners-api-openapi.yml
  format: yaml
  label: Blujay Partners API
  slug: blujay-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-partners-api-openapi.yml
- filename: blujay-io-phone-numbers-api-openapi.yml
  format: yaml
  label: Blujay Phone Numbers API
  slug: blujay-io-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-phone-numbers-api-openapi.yml
- filename: blujay-io-team-members-api-openapi.yml
  format: yaml
  label: Blujay Team Members API
  slug: blujay-io-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-team-members-api-openapi.yml
- filename: blujay-io-vcards-api-openapi.yml
  format: yaml
  label: Blujay V Cards API
  slug: blujay-io-vcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-vcards-api-openapi.yml
- filename: blujay-io-webhooks-api-openapi.yml
  format: yaml
  label: Blujay Webhooks API
  slug: blujay-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-webhooks-api-openapi.yml
- filename: blujay-io-workflows-api-openapi.yml
  format: yaml
  label: Blujay Workflows API
  slug: blujay-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blujay.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb 18 14:43:20 2027 GMT
  host: blujay.io
  hsts: false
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
name: Blujay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blujay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blujay
provider_slug: blujay-io
slug: blujay-io-domain-security
source_filename: blujay-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blujay.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:43:20 2027 GMT\n  hsts: false\ndomains:\n- domain: blujay.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blujay-io/security/blujay-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Messaging
- I Message
- SMS
- RCS
- Sales
- CRM
- Webhook
- MCP
---
