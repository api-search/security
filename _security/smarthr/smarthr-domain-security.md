---
api_specs:
- filename: smarthr-business-establishments-api-openapi.yml
  format: yaml
  label: SmartHR Business Establishments API
  slug: smarthr-business-establishments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthr/openapi/smarthr-business-establishments-api-openapi.yml
- filename: smarthr-crews-api-openapi.yml
  format: yaml
  label: SmartHR Crews API
  slug: smarthr-crews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthr/openapi/smarthr-crews-api-openapi.yml
- filename: smarthr-custom-field-templates-api-openapi.yml
  format: yaml
  label: SmartHR Custom Field Templates API
  slug: smarthr-custom-field-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthr/openapi/smarthr-custom-field-templates-api-openapi.yml
- filename: smarthr-departments-api-openapi.yml
  format: yaml
  label: SmartHR Departments API
  slug: smarthr-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthr/openapi/smarthr-departments-api-openapi.yml
- filename: smarthr-employment-types-api-openapi.yml
  format: yaml
  label: SmartHR Employment Types API
  slug: smarthr-employment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthr/openapi/smarthr-employment-types-api-openapi.yml
- filename: smarthr-webhooks-api-openapi.yml
  format: yaml
  label: SmartHR Webhooks API
  slug: smarthr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthr/openapi/smarthr-webhooks-api-openapi.yml
- filename: smarthr-default-api-openapi.yml
  format: yaml
  label: SmartHR カスタム家族項目テンプレート API
  slug: smarthr-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthr/openapi/smarthr-default-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: smarthr.jp
  spf: true
hosts:
- cert_expires: Feb  2 09:46:47 2027 GMT
  host: smarthr.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 05:53:21 2027 GMT
  host: developer.smarthr.jp
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 28 20:03:25 2027 GMT
  host: app.smarthr.jp
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SmartHR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartHR, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SmartHR
provider_slug: smarthr
slug: smarthr-domain-security
source_filename: smarthr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smarthr.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 09:46:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.smarthr.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:53:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.smarthr.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:03:25 2027 GMT\n  hsts: false\ndomains:\n- domain: smarthr.jp\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smarthr/security/smarthr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Labor Management
- Payroll
- Japan
- Employees
- Personnel
- Onboarding
- Software-as-a-Service
---
