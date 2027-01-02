---
api_specs:
- filename: plaxswap-com-accounts-api-openapi.yml
  format: yaml
  label: Plaxswap Accounts API
  slug: plaxswap-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-accounts-api-openapi.yml
- filename: plaxswap-com-checkout-api-openapi.yml
  format: yaml
  label: Plaxswap Checkout API
  slug: plaxswap-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-checkout-api-openapi.yml
- filename: plaxswap-com-merchant-account-api-openapi.yml
  format: yaml
  label: Plaxswap Merchant account API
  slug: plaxswap-com-merchant-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-merchant-account-api-openapi.yml
- filename: plaxswap-com-orders-api-openapi.yml
  format: yaml
  label: Plaxswap Orders API
  slug: plaxswap-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-orders-api-openapi.yml
- filename: plaxswap-com-partner-portal-api-openapi.yml
  format: yaml
  label: Plaxswap Partner portal API
  slug: plaxswap-com-partner-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-partner-portal-api-openapi.yml
- filename: plaxswap-com-payment-gateway-api-openapi.yml
  format: yaml
  label: Plaxswap Payment gateway API
  slug: plaxswap-com-payment-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-payment-gateway-api-openapi.yml
- filename: plaxswap-com-payment-links-api-openapi.yml
  format: yaml
  label: Plaxswap Payment links API
  slug: plaxswap-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-payment-links-api-openapi.yml
- filename: plaxswap-com-price-alerts-api-openapi.yml
  format: yaml
  label: Plaxswap Price alerts API
  slug: plaxswap-com-price-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-price-alerts-api-openapi.yml
- filename: plaxswap-com-sandbox-api-openapi.yml
  format: yaml
  label: Plaxswap Sandbox API
  slug: plaxswap-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-sandbox-api-openapi.yml
- filename: plaxswap-com-service-api-openapi.yml
  format: yaml
  label: Plaxswap Service API
  slug: plaxswap-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-service-api-openapi.yml
- filename: plaxswap-com-support-api-openapi.yml
  format: yaml
  label: Plaxswap Support API
  slug: plaxswap-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-support-api-openapi.yml
- filename: plaxswap-com-swaps-api-openapi.yml
  format: yaml
  label: Plaxswap Swaps API
  slug: plaxswap-com-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-swaps-api-openapi.yml
- filename: plaxswap-com-webhooks-api-openapi.yml
  format: yaml
  label: Plaxswap Webhooks API
  slug: plaxswap-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaxswap-com/openapi/plaxswap-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: plaxswap.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 11:11:39 2027 GMT
  host: plaxswap.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plaxswap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plaxswap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Plaxswap
provider_slug: plaxswap-com
slug: plaxswap-com-domain-security
source_filename: plaxswap-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plaxswap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 11:11:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plaxswap.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plaxswap-com/security/plaxswap-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Payments
- Wallets
- Swap
---
