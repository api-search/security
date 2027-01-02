---
api_specs:
- filename: spoofy-social-account-api-openapi.yml
  format: yaml
  label: Spoofy Account API
  slug: spoofy-social-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-account-api-openapi.yml
- filename: spoofy-social-api-keys-api-openapi.yml
  format: yaml
  label: Spoofy API keys API
  slug: spoofy-social-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-api-keys-api-openapi.yml
- filename: spoofy-social-automations-api-openapi.yml
  format: yaml
  label: Spoofy Automations API
  slug: spoofy-social-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-automations-api-openapi.yml
- filename: spoofy-social-cart-api-openapi.yml
  format: yaml
  label: Spoofy Cart API
  slug: spoofy-social-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-cart-api-openapi.yml
- filename: spoofy-social-catalog-api-openapi.yml
  format: yaml
  label: Spoofy Catalog API
  slug: spoofy-social-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-catalog-api-openapi.yml
- filename: spoofy-social-delivery-plans-api-openapi.yml
  format: yaml
  label: Spoofy Delivery plans API
  slug: spoofy-social-delivery-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-delivery-plans-api-openapi.yml
- filename: spoofy-social-deposits-api-openapi.yml
  format: yaml
  label: Spoofy Deposits API
  slug: spoofy-social-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-deposits-api-openapi.yml
- filename: spoofy-social-meta-api-openapi.yml
  format: yaml
  label: Spoofy Meta API
  slug: spoofy-social-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-meta-api-openapi.yml
- filename: spoofy-social-orders-api-openapi.yml
  format: yaml
  label: Spoofy Orders API
  slug: spoofy-social-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-orders-api-openapi.yml
- filename: spoofy-social-saved-links-api-openapi.yml
  format: yaml
  label: Spoofy Saved links API
  slug: spoofy-social-saved-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-saved-links-api-openapi.yml
- filename: spoofy-social-smm-compatible-api-openapi.yml
  format: yaml
  label: Spoofy SMM Compatible API
  slug: spoofy-social-smm-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-smm-compatible-api-openapi.yml
- filename: spoofy-social-webhooks-api-openapi.yml
  format: yaml
  label: Spoofy Webhooks API
  slug: spoofy-social-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spoofy.social
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 05:50:50 2027 GMT
  host: spoofy.social
  hsts: true
  hsts_max_age: 15552000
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
name: Spoofy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spoofy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spoofy
provider_slug: spoofy-social
slug: spoofy-social-domain-security
source_filename: spoofy-social-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spoofy.social\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 05:50:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: spoofy.social\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spoofy-social/security/spoofy-social-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Marketing
- Growth
- Automation
- Cryptocurrency
---
