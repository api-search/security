---
api_specs:
- filename: ez-texting-blocks-api-openapi.yml
  format: yaml
  label: EZ Texting Blocks API
  slug: ez-texting-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-blocks-api-openapi.yml
- filename: ez-texting-contact-fields-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Fields API
  slug: ez-texting-contact-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contact-fields-api-openapi.yml
- filename: ez-texting-contact-groups-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Groups API
  slug: ez-texting-contact-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contact-groups-api-openapi.yml
- filename: ez-texting-contacts-api-openapi.yml
  format: yaml
  label: EZ Texting Contacts API
  slug: ez-texting-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contacts-api-openapi.yml
- filename: ez-texting-conversations-api-openapi.yml
  format: yaml
  label: EZ Texting Conversations API
  slug: ez-texting-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-conversations-api-openapi.yml
- filename: ez-texting-credits-api-openapi.yml
  format: yaml
  label: EZ Texting Credits API
  slug: ez-texting-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-credits-api-openapi.yml
- filename: ez-texting-keywords-api-openapi.yml
  format: yaml
  label: EZ Texting Keywords API
  slug: ez-texting-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-keywords-api-openapi.yml
- filename: ez-texting-media-files-api-openapi.yml
  format: yaml
  label: EZ Texting Media Files API
  slug: ez-texting-media-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-media-files-api-openapi.yml
- filename: ez-texting-message-reports-api-openapi.yml
  format: yaml
  label: EZ Texting Message Reports API
  slug: ez-texting-message-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-message-reports-api-openapi.yml
- filename: ez-texting-message-templates-api-openapi.yml
  format: yaml
  label: EZ Texting Message Templates API
  slug: ez-texting-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-message-templates-api-openapi.yml
- filename: ez-texting-messages-api-openapi.yml
  format: yaml
  label: EZ Texting Messages API
  slug: ez-texting-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-messages-api-openapi.yml
- filename: ez-texting-tokens-api-openapi.yml
  format: yaml
  label: EZ Texting Tokens API
  slug: ez-texting-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-tokens-api-openapi.yml
- filename: ez-texting-webhooks-api-openapi.yml
  format: yaml
  label: EZ Texting Webhooks API
  slug: ez-texting-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eztexting.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Jan 24 22:02:34 2027 GMT
  host: www.eztexting.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 19:30:36 2027 GMT
  host: developers.eztexting.com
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
- cert_expires: Feb  5 02:17:21 2027 GMT
  host: a.eztexting.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EZ Texting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EZ Texting, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: EZ Texting
provider_slug: ez-texting
slug: ez-texting-domain-security
source_filename: ez-texting-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eztexting.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:02:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.eztexting.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:30:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: a.eztexting.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:17:21 2027 GMT\n  hsts: null\ndomains:\n- domain: eztexting.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ez-texting/security/ez-texting-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SMS
- Marketing
- Communications
- Automation
---
