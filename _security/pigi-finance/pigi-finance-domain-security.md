---
api_specs:
- filename: pigi-finance-account-api-openapi.yml
  format: yaml
  label: pigi.finance Account API
  slug: pigi-finance-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-account-api-openapi.yml
- filename: pigi-finance-auth-api-openapi.yml
  format: yaml
  label: pigi.finance Auth API
  slug: pigi-finance-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-auth-api-openapi.yml
- filename: pigi-finance-hacks-api-openapi.yml
  format: yaml
  label: pigi.finance Hacks API
  slug: pigi-finance-hacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-hacks-api-openapi.yml
- filename: pigi-finance-meta-api-openapi.yml
  format: yaml
  label: pigi.finance Meta API
  slug: pigi-finance-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-meta-api-openapi.yml
- filename: pigi-finance-protocols-api-openapi.yml
  format: yaml
  label: pigi.finance Protocols API
  slug: pigi-finance-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-protocols-api-openapi.yml
- filename: pigi-finance-rates-api-openapi.yml
  format: yaml
  label: pigi.finance Rates API
  slug: pigi-finance-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-rates-api-openapi.yml
- filename: pigi-finance-vaults-api-openapi.yml
  format: yaml
  label: pigi.finance Vaults API
  slug: pigi-finance-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-vaults-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pigi.finance
  spf: true
hosts:
- cert_expires: Feb  8 19:49:07 2027 GMT
  host: pigi.finance
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pigi.finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pigi.finance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pigi.finance
provider_slug: pigi-finance
slug: pigi-finance-domain-security
source_filename: pigi-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pigi.finance\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:49:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pigi.finance\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pigi-finance/security/pigi-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DeFi
- Vault
- Analytics
- Finance
---
