---
api_specs:
- filename: easyship-addresses-api-openapi.yml
  format: yaml
  label: Easyship Addresses API
  slug: easyship-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyship/openapi/easyship-addresses-api-openapi.yml
- filename: easyship-labels-api-openapi.yml
  format: yaml
  label: Easyship Labels API
  slug: easyship-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyship/openapi/easyship-labels-api-openapi.yml
- filename: easyship-pickups-api-openapi.yml
  format: yaml
  label: Easyship Pickups API
  slug: easyship-pickups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyship/openapi/easyship-pickups-api-openapi.yml
- filename: easyship-rates-api-openapi.yml
  format: yaml
  label: Easyship Rates API
  slug: easyship-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyship/openapi/easyship-rates-api-openapi.yml
- filename: easyship-shipments-api-openapi.yml
  format: yaml
  label: Easyship Shipments API
  slug: easyship-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyship/openapi/easyship-shipments-api-openapi.yml
- filename: easyship-trackings-api-openapi.yml
  format: yaml
  label: Easyship Trackings API
  slug: easyship-trackings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyship/openapi/easyship-trackings-api-openapi.yml
- filename: easyship-webhooks-api-openapi.yml
  format: yaml
  label: Easyship Webhooks API
  slug: easyship-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyship/openapi/easyship-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: easyship.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - stripe
hosts:
- cert_expires: Feb 13 04:32:15 2027 GMT
  host: www.easyship.com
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
- cert_expires: Jan 30 18:46:37 2027 GMT
  host: developers.easyship.com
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
- cert_expires: Feb 13 04:32:15 2027 GMT
  host: api.easyship.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Easyship Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Easyship, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Easyship
provider_slug: easyship
slug: easyship-domain-security
source_filename: easyship-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.easyship.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:32:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.easyship.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:46:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.easyship.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:32:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: easyship.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n\
  \  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easyship/security/easyship-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Shipping
- Logistics
- E-Commerce
- Fulfillment
- Cross-Border
---
