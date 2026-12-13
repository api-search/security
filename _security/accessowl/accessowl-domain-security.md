---
api_specs:
- filename: accessowl-access-requests-api-openapi.yml
  format: yaml
  label: AccessOwl Access Requests API
  slug: accessowl-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-requests-api-openapi.yml
- filename: accessowl-access-revocations-api-openapi.yml
  format: yaml
  label: AccessOwl Access Revocations API
  slug: accessowl-access-revocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-revocations-api-openapi.yml
- filename: accessowl-access-states-api-openapi.yml
  format: yaml
  label: AccessOwl Access States API
  slug: accessowl-access-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-states-api-openapi.yml
- filename: accessowl-applications-api-openapi.yml
  format: yaml
  label: AccessOwl Applications API
  slug: accessowl-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-applications-api-openapi.yml
- filename: accessowl-policies-api-openapi.yml
  format: yaml
  label: AccessOwl Policies API
  slug: accessowl-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-policies-api-openapi.yml
- filename: accessowl-users-api-openapi.yml
  format: yaml
  label: AccessOwl Users API
  slug: accessowl-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-users-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: accessowl.io
  spf: true
hosts:
- cert_expires: Jan 11 09:19:16 2027 GMT
  host: www.accessowl.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AccessOwl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AccessOwl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AccessOwl
provider_slug: accessowl
slug: accessowl-domain-security
source_filename: accessowl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.accessowl.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 09:19:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: accessowl.io\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accessowl/security/accessowl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Access Governance
- SaaS Management
- Automation
- Shadow IT
---
