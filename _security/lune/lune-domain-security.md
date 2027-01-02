---
api_specs:
- filename: lune-accounts-api-openapi.yml
  format: yaml
  label: Lune Accounts API
  slug: lune-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-accounts-api-openapi.yml
- filename: lune-analytics-api-openapi.yml
  format: yaml
  label: Lune Analytics API
  slug: lune-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-analytics-api-openapi.yml
- filename: lune-bundle-portfolios-api-openapi.yml
  format: yaml
  label: Lune Bundle portfolios API
  slug: lune-bundle-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-bundle-portfolios-api-openapi.yml
- filename: lune-bundle-selections-api-openapi.yml
  format: yaml
  label: Lune Bundle selections API
  slug: lune-bundle-selections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-bundle-selections-api-openapi.yml
- filename: lune-bundles-api-openapi.yml
  format: yaml
  label: Lune Bundles API
  slug: lune-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-bundles-api-openapi.yml
- filename: lune-client-accounts-api-openapi.yml
  format: yaml
  label: Lune Client accounts API
  slug: lune-client-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-client-accounts-api-openapi.yml
- filename: lune-emission-estimates-api-openapi.yml
  format: yaml
  label: Lune Emission estimates API
  slug: lune-emission-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-emission-estimates-api-openapi.yml
- filename: lune-emission-factors-api-openapi.yml
  format: yaml
  label: Lune Emission factors API
  slug: lune-emission-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-emission-factors-api-openapi.yml
- filename: lune-orders-api-openapi.yml
  format: yaml
  label: Lune Orders API
  slug: lune-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-orders-api-openapi.yml
- filename: lune-payments-api-openapi.yml
  format: yaml
  label: Lune Payments API
  slug: lune-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-payments-api-openapi.yml
- filename: lune-projects-api-openapi.yml
  format: yaml
  label: Lune Projects API
  slug: lune-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-projects-api-openapi.yml
- filename: lune-shipments-api-openapi.yml
  format: yaml
  label: Lune Shipments API
  slug: lune-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-shipments-api-openapi.yml
- filename: lune-sustainability-page-api-openapi.yml
  format: yaml
  label: Lune Sustainability page API
  slug: lune-sustainability-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-sustainability-page-api-openapi.yml
- filename: lune-webhook-request-api-openapi.yml
  format: yaml
  label: Lune Webhook request API
  slug: lune-webhook-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-webhook-request-api-openapi.yml
- filename: lune-webhooks-api-openapi.yml
  format: yaml
  label: Lune Webhooks API
  slug: lune-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lune/openapi/lune-webhooks-api-openapi.yml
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
  domain: lune.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 10:19:49 2027 GMT
  host: lune.co
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Mar  1 13:14:22 2027 GMT
  host: docs.lune.co
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Jan 20 10:19:49 2027 GMT
  host: api.lune.co
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lune Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lune, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Lune
provider_slug: lune
slug: lune-domain-security
source_filename: lune-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lune.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:19:49 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.lune.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:14:22 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.lune.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:19:49 2027 GMT\n  hsts: null\ndomains:\n- domain: lune.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lune/security/lune-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Logistics
- Emissions
- Carbon
- Supply Chain
- Sustainability
---
