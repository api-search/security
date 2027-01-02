---
api_specs:
- filename: uzum-api-mfo-api-openapi.yml
  format: yaml
  label: Uzum API MFO API
  slug: uzum-api-mfo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-api-mfo-api-openapi.yml
- filename: uzum-auxiliary-methods-api-openapi.yml
  format: yaml
  label: Uzum Auxiliary Methods API
  slug: uzum-auxiliary-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-auxiliary-methods-api-openapi.yml
- filename: uzum-back-to-back-payment-api-openapi.yml
  format: yaml
  label: Uzum Back-to-back Payment API
  slug: uzum-back-to-back-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-back-to-back-payment-api-openapi.yml
- filename: uzum-check-service-status-api-openapi.yml
  format: yaml
  label: Uzum Check Service Status API
  slug: uzum-check-service-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-check-service-status-api-openapi.yml
- filename: uzum-common-methods-api-openapi.yml
  format: yaml
  label: Uzum Common methods API
  slug: uzum-common-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-common-methods-api-openapi.yml
- filename: uzum-cross-border-payments-api-openapi.yml
  format: yaml
  label: Uzum Cross-border payments API
  slug: uzum-cross-border-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-cross-border-payments-api-openapi.yml
- filename: uzum-fiscalization-api-openapi.yml
  format: yaml
  label: Uzum Fiscalization API
  slug: uzum-fiscalization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-fiscalization-api-openapi.yml
- filename: uzum-from-uzbekistan-api-openapi.yml
  format: yaml
  label: Uzum From Uzbekistan API
  slug: uzum-from-uzbekistan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-from-uzbekistan-api-openapi.yml
- filename: uzum-information-retrieval-api-openapi.yml
  format: yaml
  label: Uzum Information retrieval API
  slug: uzum-information-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-information-retrieval-api-openapi.yml
- filename: uzum-managing-credit-cards-bindings-api-openapi.yml
  format: yaml
  label: Uzum Managing Credit Cards Bindings API
  slug: uzum-managing-credit-cards-bindings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-managing-credit-cards-bindings-api-openapi.yml
- filename: uzum-methods-api-openapi.yml
  format: yaml
  label: Uzum Methods API
  slug: uzum-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-methods-api-openapi.yml
- filename: uzum-one-step-payment-api-openapi.yml
  format: yaml
  label: Uzum One-Step Payment API
  slug: uzum-one-step-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-one-step-payment-api-openapi.yml
- filename: uzum-partner-api-openapi.yml
  format: yaml
  label: Uzum Partner API
  slug: uzum-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-partner-api-openapi.yml
- filename: uzum-submit-qr-code-payment-receipt-to-tax-authorities-api-openapi.yml
  format: yaml
  label: Uzum Submit QR Code Payment Receipt to Tax Authorities API
  slug: uzum-submit-qr-code-payment-receipt-to-tax-authorities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-submit-qr-code-payment-receipt-to-tax-authorities-api-openapi.yml
- filename: uzum-to-uzbekistan-api-openapi.yml
  format: yaml
  label: Uzum To Uzbekistan API
  slug: uzum-to-uzbekistan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-to-uzbekistan-api-openapi.yml
- filename: uzum-transfer-process-api-openapi.yml
  format: yaml
  label: Uzum Transfer process API
  slug: uzum-transfer-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-transfer-process-api-openapi.yml
- filename: uzum-two-step-payment-api-openapi.yml
  format: yaml
  label: Uzum Two-Step Payment API
  slug: uzum-two-step-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uzum/openapi/uzum-two-step-payment-api-openapi.yml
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
  domain: uzum.com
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
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uzumbank.uz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 23:59:59 2027 GMT
  host: uzum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: developer.uzumbank.uz
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: seller.uzum.uz
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Uzum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uzum, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Uzum
provider_slug: uzum
slug: uzum-domain-security
source_filename: uzum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uzum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.uzumbank.uz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: seller.uzum.uz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: uzum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: uzumbank.uz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uzum/security/uzum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Banking
- Financial Services
- E-Commerce
- Marketplace
- Money Transfer
- Remittances
- Buy Now Pay Later
- Acquiring
- QR Payments
- Fiscalization
- Banking as a Service
- Uzbekistan
- Central Asia
---
