---
api_specs:
- filename: sendbird-channels-api-openapi.yml
  format: yaml
  label: Sendbird Channels API
  slug: sendbird-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendbird/openapi/sendbird-channels-api-openapi.yml
- filename: sendbird-messages-api-openapi.yml
  format: yaml
  label: Sendbird Messages API
  slug: sendbird-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendbird/openapi/sendbird-messages-api-openapi.yml
- filename: sendbird-moderation-api-openapi.yml
  format: yaml
  label: Sendbird Moderation API
  slug: sendbird-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendbird/openapi/sendbird-moderation-api-openapi.yml
- filename: sendbird-users-api-openapi.yml
  format: yaml
  label: Sendbird Users API
  slug: sendbird-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendbird/openapi/sendbird-users-api-openapi.yml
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
  domain: sendbird.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jun 26 04:21:39 2027 GMT
  host: sendbird.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sendbird Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sendbird, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sendbird
provider_slug: sendbird
slug: sendbird-domain-security
source_filename: sendbird-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendbird.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 04:21:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sendbird.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendbird/security/sendbird-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Service
- Voice
- Video
- Omnichannel
- WhatsApp
- SMS
---
