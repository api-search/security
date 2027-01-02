---
api_specs:
- filename: clickatell-chat-2-pay-api-api-openapi.yml
  format: yaml
  label: Clickatell Chat 2 Pay API
  slug: clickatell-chat-2-pay-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickatell/openapi/clickatell-chat-2-pay-api-api-openapi.yml
- filename: clickatell-chat-2-pay-api-client-callbacks-api-openapi.yml
  format: yaml
  label: Clickatell Chat 2 Pay API Client Callbacks API
  slug: clickatell-chat-2-pay-api-client-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickatell/openapi/clickatell-chat-2-pay-api-client-callbacks-api-openapi.yml
- filename: clickatell-external-link-callback-api-openapi.yml
  format: yaml
  label: Clickatell External Link Callback API
  slug: clickatell-external-link-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickatell/openapi/clickatell-external-link-callback-api-openapi.yml
- filename: clickatell-one-api-api-openapi.yml
  format: yaml
  label: Clickatell One API
  slug: clickatell-one-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickatell/openapi/clickatell-one-api-api-openapi.yml
- filename: clickatell-one-api-client-callbacks-api-openapi.yml
  format: yaml
  label: Clickatell One API Client Callbacks API
  slug: clickatell-one-api-client-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickatell/openapi/clickatell-one-api-client-callbacks-api-openapi.yml
- filename: clickatell-sms-api-api-openapi.yml
  format: yaml
  label: Clickatell SMS API
  slug: clickatell-sms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickatell/openapi/clickatell-sms-api-api-openapi.yml
- filename: clickatell-sms-client-callbacks-api-openapi.yml
  format: yaml
  label: Clickatell SMS Client Callbacks API
  slug: clickatell-sms-client-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickatell/openapi/clickatell-sms-client-callbacks-api-openapi.yml
- filename: clickatell-wait-for-callback-api-openapi.yml
  format: yaml
  label: Clickatell Wait for Callback API
  slug: clickatell-wait-for-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickatell/openapi/clickatell-wait-for-callback-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clickatell.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: www.clickatell.com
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
- cert_expires: Mar  4 11:58:25 2027 GMT
  host: help.clickatell.com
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
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: chat2pay-service.clickatell.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clickatell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clickatell, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clickatell
provider_slug: clickatell
slug: clickatell-domain-security
source_filename: clickatell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clickatell.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.clickatell.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:58:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: chat2pay-service.clickatell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: clickatell.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0\
  \ issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clickatell/security/clickatell-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SMS
- WhatsApp
- Messaging
- CPaaS
- Chat Commerce
- Payments
---
