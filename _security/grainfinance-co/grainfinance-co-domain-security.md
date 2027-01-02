---
api_specs:
- filename: grainfinance-co-conversions-api-openapi.yml
  format: yaml
  label: Grain Conversions API
  slug: grainfinance-co-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-conversions-api-openapi.yml
- filename: grainfinance-co-customers-api-openapi.yml
  format: yaml
  label: Grain Customers API
  slug: grainfinance-co-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-customers-api-openapi.yml
- filename: grainfinance-co-dual-hedges-api-openapi.yml
  format: yaml
  label: Grain Dual Hedges API
  slug: grainfinance-co-dual-hedges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-dual-hedges-api-openapi.yml
- filename: grainfinance-co-grain-api-api-openapi.yml
  format: yaml
  label: Grain Grain API
  slug: grainfinance-co-grain-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-grain-api-api-openapi.yml
- filename: grainfinance-co-hedges-api-openapi.yml
  format: yaml
  label: Grain Hedges API
  slug: grainfinance-co-hedges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-hedges-api-openapi.yml
- filename: grainfinance-co-payouts-api-openapi.yml
  format: yaml
  label: Grain Payouts API
  slug: grainfinance-co-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-payouts-api-openapi.yml
- filename: grainfinance-co-pricing-api-openapi.yml
  format: yaml
  label: Grain Pricing API
  slug: grainfinance-co-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-pricing-api-openapi.yml
- filename: grainfinance-co-vendors-api-openapi.yml
  format: yaml
  label: Grain Vendors API
  slug: grainfinance-co-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-vendors-api-openapi.yml
- filename: grainfinance-co-wallets-api-openapi.yml
  format: yaml
  label: Grain Wallets API
  slug: grainfinance-co-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grainfinance-co/openapi/grainfinance-co-wallets-api-openapi.yml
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
  domain: grainfinance.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa:
  - 0 issue "starfieldtech.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: grainfinance.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 26 06:44:38 2027 GMT
  host: www.grainfinance.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 13:00:43 2027 GMT
  host: docs.grainfinance.co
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
- cert_expires: Mar  1 17:36:40 2027 GMT
  host: api.grainfinance.co
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Grain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grain, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Grain
provider_slug: grainfinance-co
slug: grainfinance-co-domain-security
source_filename: grainfinance-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.grainfinance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:44:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: docs.grainfinance.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:00:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.grainfinance.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:36:40 2027 GMT\n  hsts: null\ndomains:\n- domain: grainfinance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: grainfinance.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"starfieldtech.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grainfinance-co/security/grainfinance-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Payments
- Currency
- Embedded
---
