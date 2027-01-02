---
api_specs:
- filename: forto-bookings-api-openapi.yml
  format: yaml
  label: Forto Bookings API
  slug: forto-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forto/openapi/forto-bookings-api-openapi.yml
- filename: forto-documents-api-openapi.yml
  format: yaml
  label: Forto Documents API
  slug: forto-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forto/openapi/forto-documents-api-openapi.yml
- filename: forto-shipments-api-openapi.yml
  format: yaml
  label: Forto Shipments API
  slug: forto-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forto/openapi/forto-shipments-api-openapi.yml
- filename: forto-subscriptions-api-openapi.yml
  format: yaml
  label: Forto Subscriptions API
  slug: forto-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forto/openapi/forto-subscriptions-api-openapi.yml
- filename: forto-tokens-api-openapi.yml
  format: yaml
  label: Forto Tokens API
  slug: forto-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forto/openapi/forto-tokens-api-openapi.yml
- filename: forto-transportplans-api-openapi.yml
  format: yaml
  label: Forto TransportPlans API
  slug: forto-transportplans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forto/openapi/forto-transportplans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@forto.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: forto.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 14 06:11:25 2027 GMT
  host: forto.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 20 13:01:55 2027 GMT
  host: developers.forto.com
  hsts: true
  hsts_max_age: 31536000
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
- host: api.forto.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Forto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forto, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Forto
provider_slug: forto
slug: forto-domain-security
source_filename: forto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:11:25 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developers.forto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 13:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.forto.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: forto.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild\
  \ \"ssl.com\"\n  - 0 iodef \"mailto:security@forto.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forto/security/forto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freight
- Logistics
- Supply Chain
- Shipping
- Freight Forwarding
- EDI
- Ocean Freight
- Air Freight
- Rail Freight
- Sustainability
- Artificial Intelligence
- Platform
---
