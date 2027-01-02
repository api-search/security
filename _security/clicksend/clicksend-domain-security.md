---
api_specs:
- filename: clicksend-account-api-openapi.yml
  format: yaml
  label: ClickSend Account API
  slug: clicksend-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-account-api-openapi.yml
- filename: clicksend-contact-api-openapi.yml
  format: yaml
  label: ClickSend Contact API
  slug: clicksend-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-contact-api-openapi.yml
- filename: clicksend-email-api-openapi.yml
  format: yaml
  label: ClickSend Email API
  slug: clicksend-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-email-api-openapi.yml
- filename: clicksend-mms-api-openapi.yml
  format: yaml
  label: ClickSend MMS API
  slug: clicksend-mms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-mms-api-openapi.yml
- filename: clicksend-post-letter-api-openapi.yml
  format: yaml
  label: ClickSend Post Letter API
  slug: clicksend-post-letter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-post-letter-api-openapi.yml
- filename: clicksend-post-postcard-api-openapi.yml
  format: yaml
  label: ClickSend Post Postcard API
  slug: clicksend-post-postcard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-post-postcard-api-openapi.yml
- filename: clicksend-receipts-api-openapi.yml
  format: yaml
  label: ClickSend Receipts API
  slug: clicksend-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-receipts-api-openapi.yml
- filename: clicksend-sms-api-openapi.yml
  format: yaml
  label: ClickSend SMS API
  slug: clicksend-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-sms-api-openapi.yml
- filename: clicksend-voice-api-openapi.yml
  format: yaml
  label: ClickSend Voice API
  slug: clicksend-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-voice-api-openapi.yml
- filename: clicksend-contact-list-api-openapi.yml
  format: yaml
  label: ClickSend Contact List API
  slug: clicksend-contact-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicksend/openapi/clicksend-contact-list-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clicksend.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - hubspot
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Feb 16 11:50:45 2027 GMT
  host: www.clicksend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 11:50:45 2027 GMT
  host: developers.clicksend.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 11:50:45 2027 GMT
  host: rest.clicksend.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ClickSend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClickSend, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ClickSend
provider_slug: clicksend
slug: clicksend-domain-security
source_filename: clicksend-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clicksend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:50:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.clicksend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:50:45 2027 GMT\n  hsts: false\n- host: rest.clicksend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:50:45 2027 GMT\n  hsts: false\ndomains:\n- domain: clicksend.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - hubspot\n  - microsoft\n  - miro\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clicksend/security/clicksend-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Communications
- SMS
- MMS
- Voice
- Email
- Messaging
- CPaaS
- Fax
- Direct Mail
---
