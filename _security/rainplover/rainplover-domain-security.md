---
api_specs:
- filename: rainplover-account-api-openapi.yml
  format: yaml
  label: Rainplover Account API
  slug: rainplover-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-account-api-openapi.yml
- filename: rainplover-accounts-api-openapi.yml
  format: yaml
  label: Rainplover Accounts API
  slug: rainplover-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-accounts-api-openapi.yml
- filename: rainplover-alerts-api-openapi.yml
  format: yaml
  label: Rainplover Alerts API
  slug: rainplover-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-alerts-api-openapi.yml
- filename: rainplover-earthquakes-api-openapi.yml
  format: yaml
  label: Rainplover Earthquakes API
  slug: rainplover-earthquakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-earthquakes-api-openapi.yml
- filename: rainplover-forecast-api-openapi.yml
  format: yaml
  label: Rainplover Forecast API
  slug: rainplover-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-forecast-api-openapi.yml
- filename: rainplover-places-api-openapi.yml
  format: yaml
  label: Rainplover Places API
  slug: rainplover-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-places-api-openapi.yml
- filename: rainplover-pricing-api-openapi.yml
  format: yaml
  label: Rainplover Pricing API
  slug: rainplover-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-pricing-api-openapi.yml
- filename: rainplover-subscriptions-api-openapi.yml
  format: yaml
  label: Rainplover Subscriptions API
  slug: rainplover-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-subscriptions-api-openapi.yml
- filename: rainplover-usage-api-openapi.yml
  format: yaml
  label: Rainplover Usage API
  slug: rainplover-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rainplover.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 31 00:57:55 2027 GMT
  host: rainplover.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rainplover Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rainplover, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rainplover
provider_slug: rainplover
slug: rainplover-domain-security
source_filename: rainplover-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rainplover.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 00:57:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rainplover.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rainplover/security/rainplover-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Weather API
- Alerts
- Earthquakes
- AI Agents
- Developers
- Subscription
- Data
---
