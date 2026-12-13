---
api_specs:
- filename: amdocs-billing-api-openapi.yml
  format: yaml
  label: Amdocs Billing API
  slug: amdocs-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amdocs/openapi/amdocs-billing-api-openapi.yml
- filename: amdocs-customers-api-openapi.yml
  format: yaml
  label: Amdocs Customers API
  slug: amdocs-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amdocs/openapi/amdocs-customers-api-openapi.yml
- filename: amdocs-products-api-openapi.yml
  format: yaml
  label: Amdocs Products API
  slug: amdocs-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amdocs/openapi/amdocs-products-api-openapi.yml
- filename: amdocs-subscriptions-api-openapi.yml
  format: yaml
  label: Amdocs Subscriptions API
  slug: amdocs-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amdocs/openapi/amdocs-subscriptions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: amdocs.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: amdocs-dbs.com
  spf: true
hosts:
- cert_expires: Jan 17 11:37:01 2027 GMT
  host: www.amdocs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: devportal.amdocs-dbs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: developer.m1amdocs.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amdocs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amdocs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amdocs
provider_slug: amdocs
slug: amdocs-domain-security
source_filename: amdocs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.amdocs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 11:37:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: devportal.amdocs-dbs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.m1amdocs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: amdocs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: amdocs-dbs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amdocs/security/amdocs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- BSS
- OSS
- Billing
- Customer Management
- MVNO
- 5G
- Software-as-a-Service
- Real-Time
- Subscription Billing
---
