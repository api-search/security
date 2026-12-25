---
api_specs:
- filename: spring-in-africa-airtime-api-api-openapi.yml
  format: yaml
  label: Spring in Africa Airtime API
  slug: spring-in-africa-airtime-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-airtime-api-api-openapi.yml
- filename: spring-in-africa-cards-api-api-openapi.yml
  format: yaml
  label: Spring in Africa Cards API
  slug: spring-in-africa-cards-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-cards-api-api-openapi.yml
- filename: spring-in-africa-payouts-api-api-openapi.yml
  format: yaml
  label: Spring in Africa Payouts API
  slug: spring-in-africa-payouts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-payouts-api-api-openapi.yml
- filename: spring-in-africa-self-api-openapi.yml
  format: yaml
  label: Spring in Africa Self API
  slug: spring-in-africa-self-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-self-api-openapi.yml
- filename: spring-in-africa-wallets-api-api-openapi.yml
  format: yaml
  label: Spring in Africa Wallets API
  slug: spring-in-africa-wallets-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-wallets-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: springinafrica.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 21:32:06 2027 GMT
  host: www.springinafrica.com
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
name: Spring in Africa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spring in Africa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Spring in Africa
provider_slug: spring-in-africa
slug: spring-in-africa-domain-security
source_filename: spring-in-africa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.springinafrica.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:32:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: springinafrica.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spring-in-africa/security/spring-in-africa-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Fintech
- Digital Wallets
- Payments
- Africa
- Cryptocurrency
- Digital Assets
---
