---
api_specs:
- filename: edf-energy-account-import-api-openapi.yml
  format: yaml
  label: EDF Energy Account Import API
  slug: edf-energy-account-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-account-import-api-openapi.yml
- filename: edf-energy-data-import-api-openapi.yml
  format: yaml
  label: EDF Energy Data Import API
  slug: edf-energy-data-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-data-import-api-openapi.yml
- filename: edf-energy-external-client-healthcheck-api-openapi.yml
  format: yaml
  label: EDF Energy External Client Healthcheck API
  slug: edf-energy-external-client-healthcheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-external-client-healthcheck-api-openapi.yml
- filename: edf-energy-external-events-api-openapi.yml
  format: yaml
  label: EDF Energy External Events API
  slug: edf-energy-external-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-external-events-api-openapi.yml
- filename: edf-energy-post-account-import-api-openapi.yml
  format: yaml
  label: EDF Energy Post Account Import API
  slug: edf-energy-post-account-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-post-account-import-api-openapi.yml
- filename: edf-energy-query-api-openapi.yml
  format: yaml
  label: EDF Energy Query API
  slug: edf-energy-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-query-api-openapi.yml
- filename: edf-energy-accounts-api-openapi.yml
  format: yaml
  label: EDF Energy Accounts API
  slug: edf-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-accounts-api-openapi.yml
- filename: edf-energy-electricity-meter-points-api-openapi.yml
  format: yaml
  label: EDF Energy Electricity Meter Points API
  slug: edf-energy-electricity-meter-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-electricity-meter-points-api-openapi.yml
- filename: edf-energy-gas-meter-points-api-openapi.yml
  format: yaml
  label: EDF Energy Gas Meter Points API
  slug: edf-energy-gas-meter-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-gas-meter-points-api-openapi.yml
- filename: edf-energy-industry-api-openapi.yml
  format: yaml
  label: EDF Energy Industry API
  slug: edf-energy-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-industry-api-openapi.yml
- filename: edf-energy-orders-api-openapi.yml
  format: yaml
  label: EDF Energy Orders API
  slug: edf-energy-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-orders-api-openapi.yml
- filename: edf-energy-payment-intents-api-openapi.yml
  format: yaml
  label: EDF Energy Payment Intents API
  slug: edf-energy-payment-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-payment-intents-api-openapi.yml
- filename: edf-energy-products-api-openapi.yml
  format: yaml
  label: EDF Energy Products API
  slug: edf-energy-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-products-api-openapi.yml
- filename: edf-energy-quotes-api-openapi.yml
  format: yaml
  label: EDF Energy Quotes API
  slug: edf-energy-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-quotes-api-openapi.yml
- filename: edf-energy-voice-api-openapi.yml
  format: yaml
  label: EDF Energy Voice API
  slug: edf-energy-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edf-energy/openapi/edf-energy-voice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: edfenergy.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: edfgb-kraken.energy
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.edfenergy.com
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
- cert_expires: May 14 23:59:59 2027 GMT
  host: developer.edfgb-kraken.energy
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: api.edfgb-kraken.energy
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EDF Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EDF Energy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EDF Energy
provider_slug: edf-energy
slug: edf-energy-domain-security
source_filename: edf-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.edfenergy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.edfgb-kraken.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.edfgb-kraken.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: edfenergy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: edfgb-kraken.energy\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edf-energy/security/edf-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- United Kingdom
- Utilities
- Electricity
- Gas
- Energy Retailer
- Energy Supplier
- Smart Metering
- Nuclear
- Renewables
- EV Charging
- Demand Response
- Tariffs
- Energy Markets
---
