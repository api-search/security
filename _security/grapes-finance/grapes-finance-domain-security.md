---
api_specs:
- filename: grapes-finance-contacts-api-openapi.yml
  format: yaml
  label: Grapes Finance Contacts API
  slug: grapes-finance-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grapes-finance/openapi/grapes-finance-contacts-api-openapi.yml
- filename: grapes-finance-kyc-api-openapi.yml
  format: yaml
  label: Grapes Finance KYC API
  slug: grapes-finance-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grapes-finance/openapi/grapes-finance-kyc-api-openapi.yml
- filename: grapes-finance-orders-api-openapi.yml
  format: yaml
  label: Grapes Finance Orders API
  slug: grapes-finance-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grapes-finance/openapi/grapes-finance-orders-api-openapi.yml
- filename: grapes-finance-organizations-api-openapi.yml
  format: yaml
  label: Grapes Finance Organizations API
  slug: grapes-finance-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grapes-finance/openapi/grapes-finance-organizations-api-openapi.yml
- filename: grapes-finance-users-api-openapi.yml
  format: yaml
  label: Grapes Finance Users API
  slug: grapes-finance-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grapes-finance/openapi/grapes-finance-users-api-openapi.yml
- filename: grapes-finance-wallets-api-openapi.yml
  format: yaml
  label: Grapes Finance Wallets API
  slug: grapes-finance-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grapes-finance/openapi/grapes-finance-wallets-api-openapi.yml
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
  domain: grapesfinance.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- host: grapesfinance.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 19 19:52:17 2027 GMT
  host: docs.grapesfinance.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.demo.grapesfinance.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Grapes Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grapes Finance, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Grapes Finance
provider_slug: grapes-finance
slug: grapes-finance-domain-security
source_filename: grapes-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grapesfinance.com\n  https_record:\n    present: false\n  https: false\n- host: docs.grapesfinance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:52:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.demo.grapesfinance.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: grapesfinance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grapes-finance/security/grapes-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Stablecoins
- On-Ramp
- Off-Ramp
- Fiat
- Payments
- Cryptocurrency
- Embedded Finance
---
