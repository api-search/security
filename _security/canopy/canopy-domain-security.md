---
api_specs:
- filename: canopy-consent-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Consent API
  slug: canopy-consent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-consent-api-api-openapi.yml
- filename: canopy-enrichment-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Enrichment API
  slug: canopy-enrichment-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-enrichment-api-api-openapi.yml
- filename: canopy-misc-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Misc API
  slug: canopy-misc-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-misc-api-api-openapi.yml
- filename: canopy-monitorings-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Monitorings API
  slug: canopy-monitorings-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-monitorings-api-api-openapi.yml
- filename: canopy-policy-check-team-setting-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Policy Check Team Setting API
  slug: canopy-policy-check-team-setting-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-policy-check-team-setting-api-api-openapi.yml
- filename: canopy-policy-forms-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Policy Forms API
  slug: canopy-policy-forms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-policy-forms-api-api-openapi.yml
- filename: canopy-policy-search-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Policy Search API
  slug: canopy-policy-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-policy-search-api-api-openapi.yml
- filename: canopy-pulls-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Pulls API
  slug: canopy-pulls-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-pulls-api-api-openapi.yml
- filename: canopy-servicings-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Servicings API
  slug: canopy-servicings-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-servicings-api-api-openapi.yml
- filename: canopy-teams-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Teams API
  slug: canopy-teams-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-teams-api-api-openapi.yml
- filename: canopy-webhooks-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Webhooks API
  slug: canopy-webhooks-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-webhooks-api-api-openapi.yml
- filename: canopy-whitelabel-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Whitelabel API
  slug: canopy-whitelabel-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-whitelabel-api-api-openapi.yml
- filename: canopy-widgets-api-api-openapi.yml
  format: yaml
  label: Canopy Connect Widgets API
  slug: canopy-widgets-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canopy/openapi/canopy-widgets-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usecanopy.com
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
  - google
  - microsoft
  - notion
  - slack
  - stripe
hosts:
- cert_expires: Jan 28 19:57:30 2027 GMT
  host: www.usecanopy.com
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
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: app.usecanopy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Canopy Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Canopy Connect, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Canopy Connect
provider_slug: canopy
slug: canopy-domain-security
source_filename: canopy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usecanopy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:57:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.usecanopy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usecanopy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canopy/security/canopy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Auto Insurance
- Casualty
- Financial Services
- Home Insurance
- Insurance
- Insurance Verification
- Property
---
