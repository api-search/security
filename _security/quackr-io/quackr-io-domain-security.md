---
api_specs:
- filename: quackr-io-account-api-openapi.yml
  format: yaml
  label: Quackr Account API
  slug: quackr-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-account-api-openapi.yml
- filename: quackr-io-inventory-api-openapi.yml
  format: yaml
  label: Quackr Inventory API
  slug: quackr-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-inventory-api-openapi.yml
- filename: quackr-io-per-service-numbers-api-openapi.yml
  format: yaml
  label: Quackr Per-Service Numbers API
  slug: quackr-io-per-service-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-per-service-numbers-api-openapi.yml
- filename: quackr-io-phone-numbers-unlimited-api-openapi.yml
  format: yaml
  label: Quackr Phone Numbers (Unlimited) API
  slug: quackr-io-phone-numbers-unlimited-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-phone-numbers-unlimited-api-openapi.yml
- filename: quackr-io-proxy-sub-users-api-openapi.yml
  format: yaml
  label: Quackr Proxy Sub-users API
  slug: quackr-io-proxy-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-proxy-sub-users-api-openapi.yml
- filename: quackr-io-residential-proxies-api-openapi.yml
  format: yaml
  label: Quackr Residential Proxies API
  slug: quackr-io-residential-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-residential-proxies-api-openapi.yml
- filename: quackr-io-share-links-api-openapi.yml
  format: yaml
  label: Quackr Share Links API
  slug: quackr-io-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-share-links-api-openapi.yml
- filename: quackr-io-virtual-cards-api-openapi.yml
  format: yaml
  label: Quackr Virtual Cards API
  slug: quackr-io-virtual-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-virtual-cards-api-openapi.yml
- filename: quackr-io-webhooks-api-openapi.yml
  format: yaml
  label: Quackr Webhooks API
  slug: quackr-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quackr.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 19:36:31 2027 GMT
  host: quackr.io
  hsts: false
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
- cert_expires: Feb  1 00:55:48 2027 GMT
  host: api.quackr.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quackr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quackr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quackr
provider_slug: quackr-io
slug: quackr-io-domain-security
source_filename: quackr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quackr.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:36:31 2027 GMT\n  hsts: false\n- host: api.quackr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 00:55:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quackr.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quackr-io/security/quackr-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Communications
- Privacy
- Virtual Numbers
- Telephony
- SMS
- Virtual Cards
- Proxies
---
