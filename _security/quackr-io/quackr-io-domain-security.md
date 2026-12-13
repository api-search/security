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
- filename: quackr-io-residential-proxies-api-openapi.yml
  format: yaml
  label: Quackr Residential Proxies API
  slug: quackr-io-residential-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-residential-proxies-api-openapi.yml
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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quackr.io
  spf: true
hosts:
- cert_expires: Dec 24 14:02:23 2026 GMT
  host: quackr.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quackr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quackr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quackr
provider_slug: quackr-io
slug: quackr-io-domain-security
source_filename: quackr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quackr.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 14:02:23 2026 GMT\n  hsts: false\ndomains:\n- domain: quackr.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quackr-io/security/quackr-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Communications
- Privacy
- Virtual Numbers
- Telephony
---
