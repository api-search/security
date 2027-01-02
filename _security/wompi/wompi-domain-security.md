---
api_specs:
- filename: wompi-merchants-api-openapi.yml
  format: yaml
  label: Wompi Merchants API
  slug: wompi-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wompi/openapi/wompi-merchants-api-openapi.yml
- filename: wompi-payment-links-api-openapi.yml
  format: yaml
  label: Wompi Payment Links API
  slug: wompi-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wompi/openapi/wompi-payment-links-api-openapi.yml
- filename: wompi-payment-sources-api-openapi.yml
  format: yaml
  label: Wompi Payment Sources API
  slug: wompi-payment-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wompi/openapi/wompi-payment-sources-api-openapi.yml
- filename: wompi-pse-api-openapi.yml
  format: yaml
  label: Wompi PSE API
  slug: wompi-pse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wompi/openapi/wompi-pse-api-openapi.yml
- filename: wompi-tokenization-api-openapi.yml
  format: yaml
  label: Wompi Tokenization API
  slug: wompi-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wompi/openapi/wompi-tokenization-api-openapi.yml
- filename: wompi-transactions-api-openapi.yml
  format: yaml
  label: Wompi Transactions API
  slug: wompi-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wompi/openapi/wompi-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wompi.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - notion
hosts:
- cert_expires: May 27 08:55:40 2027 GMT
  host: wompi.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  2 17:06:39 2027 GMT
  host: docs.wompi.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 16:10:58 2027 GMT
  host: production.wompi.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wompi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wompi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wompi
provider_slug: wompi
slug: wompi-domain-security
source_filename: wompi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wompi.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 08:55:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.wompi.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 17:06:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: production.wompi.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 16:10:58 2027 GMT\n  hsts: null\ndomains:\n- domain: wompi.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wompi/security/wompi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Colombia
- Latin America
- Payment Gateway
- PSE
- Nequi
---
