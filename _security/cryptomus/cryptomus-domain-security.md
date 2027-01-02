---
api_specs:
- filename: cryptomus-recurring-payments-api-openapi.yml
  format: yaml
  label: Cryptomus Recurring Payments API
  slug: cryptomus-recurring-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptomus/openapi/cryptomus-recurring-payments-api-openapi.yml
- filename: cryptomus-exchange-api-openapi.yml
  format: yaml
  label: Cryptomus Exchange API
  slug: cryptomus-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptomus/openapi/cryptomus-exchange-api-openapi.yml
- filename: cryptomus-payments-api-openapi.yml
  format: yaml
  label: Cryptomus Payments API
  slug: cryptomus-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptomus/openapi/cryptomus-payments-api-openapi.yml
- filename: cryptomus-payouts-api-openapi.yml
  format: yaml
  label: Cryptomus Payouts API
  slug: cryptomus-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptomus/openapi/cryptomus-payouts-api-openapi.yml
- filename: cryptomus-recurring-payments-api-openapi.yml
  format: yaml
  label: Cryptomus Recurring Payments API
  slug: cryptomus-recurring-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptomus/openapi/cryptomus-recurring-payments-api-openapi.yml
- filename: cryptomus-wallets-api-openapi.yml
  format: yaml
  label: Cryptomus Wallets API
  slug: cryptomus-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptomus/openapi/cryptomus-wallets-api-openapi.yml
- filename: cryptomus-webhooks-api-openapi.yml
  format: yaml
  label: Cryptomus Webhooks API
  slug: cryptomus-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptomus/openapi/cryptomus-webhooks-api-openapi.yml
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
  domain: cryptomus.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 21:20:20 2027 GMT
  host: cryptomus.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 21:20:28 2027 GMT
  host: doc.cryptomus.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 21:19:46 2027 GMT
  host: api.cryptomus.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cryptomus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cryptomus, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cryptomus
provider_slug: cryptomus
slug: cryptomus-domain-security
source_filename: cryptomus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cryptomus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:20:20 2027 GMT\n  hsts: false\n- host: doc.cryptomus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:20:28 2027 GMT\n  hsts: false\n- host: api.cryptomus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:19:46 2027 GMT\n  hsts: false\ndomains:\n- domain: cryptomus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cryptomus/security/cryptomus-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cryptocurrency
- Payments
- Invoices
- Payouts
- Exchange Rates
- Crypto Gateway
---
