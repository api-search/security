---
api_specs:
- filename: hooklogic-criteo-accounts-api-openapi.yml
  format: yaml
  label: HookLogic (Criteo) Accounts API
  slug: hooklogic-criteo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklogic-criteo/openapi/hooklogic-criteo-accounts-api-openapi.yml
- filename: hooklogic-criteo-analytics-api-openapi.yml
  format: yaml
  label: HookLogic (Criteo) Analytics API
  slug: hooklogic-criteo-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklogic-criteo/openapi/hooklogic-criteo-analytics-api-openapi.yml
- filename: hooklogic-criteo-audience-api-openapi.yml
  format: yaml
  label: HookLogic (Criteo) Audience API
  slug: hooklogic-criteo-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklogic-criteo/openapi/hooklogic-criteo-audience-api-openapi.yml
- filename: hooklogic-criteo-balance-api-openapi.yml
  format: yaml
  label: HookLogic (Criteo) Balance API
  slug: hooklogic-criteo-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklogic-criteo/openapi/hooklogic-criteo-balance-api-openapi.yml
- filename: hooklogic-criteo-billing-api-openapi.yml
  format: yaml
  label: HookLogic (Criteo) Billing API
  slug: hooklogic-criteo-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklogic-criteo/openapi/hooklogic-criteo-billing-api-openapi.yml
- filename: hooklogic-criteo-campaign-api-openapi.yml
  format: yaml
  label: HookLogic (Criteo) Campaign API
  slug: hooklogic-criteo-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklogic-criteo/openapi/hooklogic-criteo-campaign-api-openapi.yml
- filename: hooklogic-criteo-catalog-api-openapi.yml
  format: yaml
  label: HookLogic (Criteo) Catalog API
  slug: hooklogic-criteo-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklogic-criteo/openapi/hooklogic-criteo-catalog-api-openapi.yml
- filename: hooklogic-criteo-gateway-api-openapi.yml
  format: yaml
  label: HookLogic (Criteo) Gateway API
  slug: hooklogic-criteo-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklogic-criteo/openapi/hooklogic-criteo-gateway-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: criteo.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Mar 13 12:36:14 2027 GMT
  host: www.criteo.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 14:51:29 2027 GMT
  host: developers.criteo.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 14 23:59:59 2027 GMT
  host: api.criteo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HookLogic (Criteo) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HookLogic (Criteo), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HookLogic (Criteo)
provider_slug: hooklogic-criteo
slug: hooklogic-criteo-domain-security
source_filename: hooklogic-criteo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.criteo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 12:36:14 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developers.criteo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 14:51:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.criteo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: criteo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hooklogic-criteo/security/hooklogic-criteo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Commerce
- Retail Media
- Advertising
- E-Commerce
- Marketing
- Retail
- A2A
---
