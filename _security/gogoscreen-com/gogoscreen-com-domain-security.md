---
api_specs:
- filename: gogoscreen-com-account-api-openapi.yml
  format: yaml
  label: GogoScreen Account API
  slug: gogoscreen-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-account-api-openapi.yml
- filename: gogoscreen-com-assistant-api-openapi.yml
  format: yaml
  label: GogoScreen Assistant API
  slug: gogoscreen-com-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-assistant-api-openapi.yml
- filename: gogoscreen-com-catalog-api-openapi.yml
  format: yaml
  label: GogoScreen Catalog API
  slug: gogoscreen-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-catalog-api-openapi.yml
- filename: gogoscreen-com-keys-api-openapi.yml
  format: yaml
  label: GogoScreen Keys API
  slug: gogoscreen-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-keys-api-openapi.yml
- filename: gogoscreen-com-marketing-api-openapi.yml
  format: yaml
  label: GogoScreen Marketing API
  slug: gogoscreen-com-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-marketing-api-openapi.yml
- filename: gogoscreen-com-renders-api-openapi.yml
  format: yaml
  label: GogoScreen Renders API
  slug: gogoscreen-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-renders-api-openapi.yml
- filename: gogoscreen-com-storyboards-api-openapi.yml
  format: yaml
  label: GogoScreen Storyboards API
  slug: gogoscreen-com-storyboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-storyboards-api-openapi.yml
- filename: gogoscreen-com-templates-api-openapi.yml
  format: yaml
  label: GogoScreen Templates API
  slug: gogoscreen-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-templates-api-openapi.yml
- filename: gogoscreen-com-usage-api-openapi.yml
  format: yaml
  label: GogoScreen Usage API
  slug: gogoscreen-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-usage-api-openapi.yml
- filename: gogoscreen-com-voices-api-openapi.yml
  format: yaml
  label: GogoScreen Voices API
  slug: gogoscreen-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-voices-api-openapi.yml
- filename: gogoscreen-com-wallet-api-openapi.yml
  format: yaml
  label: GogoScreen Wallet API
  slug: gogoscreen-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-wallet-api-openapi.yml
- filename: gogoscreen-com-webhooks-api-openapi.yml
  format: yaml
  label: GogoScreen Webhooks API
  slug: gogoscreen-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gogoscreen-com/openapi/gogoscreen-com-webhooks-api-openapi.yml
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
  domain: gogoscreen.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 22:34:11 2027 GMT
  host: gogoscreen.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 00:51:35 2027 GMT
  host: api.gogoscreen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GogoScreen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GogoScreen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GogoScreen
provider_slug: gogoscreen-com
slug: gogoscreen-com-domain-security
source_filename: gogoscreen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gogoscreen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 22:34:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gogoscreen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:51:35 2027 GMT\n  hsts: null\ndomains:\n- domain: gogoscreen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gogoscreen-com/security/gogoscreen-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- demo video
- Web App
- Developers
---
