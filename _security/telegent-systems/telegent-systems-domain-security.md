---
api_specs:
- filename: telegent-systems-accounts-api-openapi.yml
  format: yaml
  label: Telegent Systems Accounts API
  slug: telegent-systems-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-accounts-api-openapi.yml
- filename: telegent-systems-distributors-api-openapi.yml
  format: yaml
  label: Telegent Systems Distributors API
  slug: telegent-systems-distributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-distributors-api-openapi.yml
- filename: telegent-systems-healthstatus-api-openapi.yml
  format: yaml
  label: Telegent Systems Health Status API
  slug: telegent-systems-healthstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-healthstatus-api-openapi.yml
- filename: telegent-systems-message-api-openapi.yml
  format: yaml
  label: Telegent Systems Message API
  slug: telegent-systems-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-message-api-openapi.yml
- filename: telegent-systems-numbers-api-openapi.yml
  format: yaml
  label: Telegent Systems Numbers API
  slug: telegent-systems-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-numbers-api-openapi.yml
- filename: telegent-systems-oauth2-api-openapi.yml
  format: yaml
  label: Telegent Systems O Auth2 API
  slug: telegent-systems-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-oauth2-api-openapi.yml
- filename: telegent-systems-packages-api-openapi.yml
  format: yaml
  label: Telegent Systems Packages API
  slug: telegent-systems-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-packages-api-openapi.yml
- filename: telegent-systems-products-api-openapi.yml
  format: yaml
  label: Telegent Systems Products API
  slug: telegent-systems-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-products-api-openapi.yml
- filename: telegent-systems-services-api-openapi.yml
  format: yaml
  label: Telegent Systems Services API
  slug: telegent-systems-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-services-api-openapi.yml
- filename: telegent-systems-sims-api-openapi.yml
  format: yaml
  label: Telegent Systems Sims API
  slug: telegent-systems-sims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-sims-api-openapi.yml
- filename: telegent-systems-sip-api-openapi.yml
  format: yaml
  label: Telegent Systems Sip API
  slug: telegent-systems-sip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-sip-api-openapi.yml
- filename: telegent-systems-subscribers-api-openapi.yml
  format: yaml
  label: Telegent Systems Subscribers API
  slug: telegent-systems-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-subscribers-api-openapi.yml
- filename: telegent-systems-subscriptions-api-openapi.yml
  format: yaml
  label: Telegent Systems Subscriptions API
  slug: telegent-systems-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-subscriptions-api-openapi.yml
- filename: telegent-systems-voice-api-openapi.yml
  format: yaml
  label: Telegent Systems Voice API
  slug: telegent-systems-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-voice-api-openapi.yml
- filename: telegent-systems-webhooks-api-openapi.yml
  format: yaml
  label: Telegent Systems Webhooks API
  slug: telegent-systems-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-webhooks-api-openapi.yml
- filename: telegent-systems-work-groups-api-openapi.yml
  format: yaml
  label: Telegent Systems Work Groups API
  slug: telegent-systems-work-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegent-systems/openapi/telegent-systems-work-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: telegent.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - dropbox
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Feb 20 04:05:05 2027 GMT
  host: www.telegent.com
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
name: Telegent Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Telegent Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Telegent Systems
provider_slug: telegent-systems
slug: telegent-systems-domain-security
source_filename: telegent-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.telegent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:05:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: telegent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - dropbox\n  - microsoft\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/telegent-systems/security/telegent-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Mobile Network
- AI Agents
- MVNO
- Messaging
- Voice
- mPaaS
- Unified Communications
---
