---
api_specs:
- filename: bakkt-accounts-api-openapi.yml
  format: yaml
  label: Bakkt Accounts API
  slug: bakkt-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-accounts-api-openapi.yml
- filename: bakkt-authorization-api-openapi.yml
  format: yaml
  label: Bakkt Authorization API
  slug: bakkt-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-authorization-api-openapi.yml
- filename: bakkt-block-trade-allocate-api-openapi.yml
  format: yaml
  label: Bakkt Block Trade & Allocate API
  slug: bakkt-block-trade-allocate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-block-trade-allocate-api-openapi.yml
- filename: bakkt-configuration-and-status-api-openapi.yml
  format: yaml
  label: Bakkt Configuration and Status API
  slug: bakkt-configuration-and-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-configuration-and-status-api-openapi.yml
- filename: bakkt-currency-onboarding-api-openapi.yml
  format: yaml
  label: Bakkt Currency Onboarding API
  slug: bakkt-currency-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-currency-onboarding-api-openapi.yml
- filename: bakkt-documents-api-openapi.yml
  format: yaml
  label: Bakkt Documents API
  slug: bakkt-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-documents-api-openapi.yml
- filename: bakkt-fiat-onboarding-api-openapi.yml
  format: yaml
  label: Bakkt Fiat Onboarding API
  slug: bakkt-fiat-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-fiat-onboarding-api-openapi.yml
- filename: bakkt-gift-api-openapi.yml
  format: yaml
  label: Bakkt Gift API
  slug: bakkt-gift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-gift-api-openapi.yml
- filename: bakkt-instruments-api-openapi.yml
  format: yaml
  label: Bakkt Instruments API
  slug: bakkt-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-instruments-api-openapi.yml
- filename: bakkt-jurisdictions-api-openapi.yml
  format: yaml
  label: Bakkt Jurisdictions API
  slug: bakkt-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-jurisdictions-api-openapi.yml
- filename: bakkt-orders-api-openapi.yml
  format: yaml
  label: Bakkt Orders API
  slug: bakkt-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-orders-api-openapi.yml
- filename: bakkt-partner-connectivity-api-openapi.yml
  format: yaml
  label: Bakkt Partner Connectivity API
  slug: bakkt-partner-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-partner-connectivity-api-openapi.yml
- filename: bakkt-partner-party-funding-api-openapi.yml
  format: yaml
  label: Bakkt Partner Party Funding API
  slug: bakkt-partner-party-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-partner-party-funding-api-openapi.yml
- filename: bakkt-partner-party-kyc-api-openapi.yml
  format: yaml
  label: Bakkt Partner Party Kyc API
  slug: bakkt-partner-party-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-partner-party-kyc-api-openapi.yml
- filename: bakkt-partner-party-linking-api-openapi.yml
  format: yaml
  label: Bakkt Partner Party Linking API
  slug: bakkt-partner-party-linking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-partner-party-linking-api-openapi.yml
- filename: bakkt-positions-api-openapi.yml
  format: yaml
  label: Bakkt Positions API
  slug: bakkt-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-positions-api-openapi.yml
- filename: bakkt-transfers-api-openapi.yml
  format: yaml
  label: Bakkt Transfers API
  slug: bakkt-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bakkt/openapi/bakkt-transfers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bakkt.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  1 13:30:18 2027 GMT
  host: bakkt.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: bakkt.readme.io
  hsts: null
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
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.bakkt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bakkt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bakkt, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bakkt
provider_slug: bakkt
slug: bakkt-domain-security
source_filename: bakkt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bakkt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:30:18 2027 GMT\n  hsts: false\n- host: bakkt.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: null\n- host: api.bakkt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bakkt.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bakkt/security/bakkt-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Web3
- Cryptocurrency
- Digital Assets
- Trading
- Payments
- Fiat On-Ramp
- Custody
- Webhook
- FIX Protocol
---
