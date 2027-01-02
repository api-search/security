---
api_specs:
- filename: appdome-api-account-maintenance-api-openapi.yml
  format: yaml
  label: Appdome API Account Maintenance API
  slug: appdome-api-account-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-api-account-maintenance-api-openapi.yml
- filename: appdome-api-team-management-api-openapi.yml
  format: yaml
  label: Appdome API Team Management API
  slug: appdome-api-team-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-api-team-management-api-openapi.yml
- filename: appdome-api-user-management-api-openapi.yml
  format: yaml
  label: Appdome API User Management API
  slug: appdome-api-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-api-user-management-api-openapi.yml
- filename: appdome-app-validation-api-openapi.yml
  format: yaml
  label: Appdome App Validation API
  slug: appdome-app-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-app-validation-api-openapi.yml
- filename: appdome-device-match-api-openapi.yml
  format: yaml
  label: Appdome Device Match API
  slug: appdome-device-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-device-match-api-openapi.yml
- filename: appdome-secure-certificate-api-openapi.yml
  format: yaml
  label: Appdome Secure Certificate API
  slug: appdome-secure-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-secure-certificate-api-openapi.yml
- filename: appdome-tasks-api-openapi.yml
  format: yaml
  label: Appdome Tasks API
  slug: appdome-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdome/openapi/appdome-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appdome.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: appdome.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 01:29:35 2027 GMT
  host: apis.appdome.com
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
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: fusion.appdome.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Appdome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Appdome, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Appdome
provider_slug: appdome
slug: appdome-domain-security
source_filename: appdome-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appdome.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apis.appdome.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:29:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fusion.appdome.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: appdome.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appdome/security/appdome-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile App Security
- Mobile App Defense
- DevSecOps
- Application Security
- Mobile
- CI/CD
- App Signing
- Fraud Prevention
- Code Signing
- Developer Tools
---
