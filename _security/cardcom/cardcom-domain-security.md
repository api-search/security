---
api_specs:
- filename: cardcom-account-api-openapi.yml
  format: yaml
  label: Cardcom Account API
  slug: cardcom-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-account-api-openapi.yml
- filename: cardcom-companyoperations-api-openapi.yml
  format: yaml
  label: Cardcom Company Operations API
  slug: cardcom-companyoperations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-companyoperations-api-openapi.yml
- filename: cardcom-documents-api-openapi.yml
  format: yaml
  label: Cardcom Documents API
  slug: cardcom-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-documents-api-openapi.yml
- filename: cardcom-financial-api-openapi.yml
  format: yaml
  label: Cardcom Financial API
  slug: cardcom-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-financial-api-openapi.yml
- filename: cardcom-lowprofile-api-openapi.yml
  format: yaml
  label: Cardcom Low Profile API
  slug: cardcom-lowprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-lowprofile-api-openapi.yml
- filename: cardcom-recuringpayments-api-openapi.yml
  format: yaml
  label: Cardcom Recuring Payments API
  slug: cardcom-recuringpayments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-recuringpayments-api-openapi.yml
- filename: cardcom-suspendeddealsjson-api-openapi.yml
  format: yaml
  label: Cardcom Suspended Deals JSON API
  slug: cardcom-suspendeddealsjson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-suspendeddealsjson-api-openapi.yml
- filename: cardcom-taptransactions-api-openapi.yml
  format: yaml
  label: Cardcom Tap Transactions API
  slug: cardcom-taptransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-taptransactions-api-openapi.yml
- filename: cardcom-transactions-api-openapi.yml
  format: yaml
  label: Cardcom Transactions API
  slug: cardcom-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardcom/openapi/cardcom-transactions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: cardcom.solutions
  spf: true
hosts:
- cert_expires: Jan 25 18:03:54 2027 GMT
  host: www.cardcom.solutions
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cardcom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cardcom, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cardcom
provider_slug: cardcom
slug: cardcom-domain-security
source_filename: cardcom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cardcom.solutions\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:03:54 2027 GMT\n  hsts: false\ndomains:\n- domain: cardcom.solutions\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cardcom/security/cardcom-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Payments
- Fintech
- Merchant Services
---
