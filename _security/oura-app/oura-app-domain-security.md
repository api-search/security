---
api_specs:
- filename: oura-app-account-api-openapi.yml
  format: yaml
  label: Oura App Account API
  slug: oura-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-account-api-openapi.yml
- filename: oura-app-auth-cookie-api-openapi.yml
  format: yaml
  label: Oura App Auth Cookie API
  slug: oura-app-auth-cookie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-auth-cookie-api-openapi.yml
- filename: oura-app-auth-flow-api-openapi.yml
  format: yaml
  label: Oura App Auth Flow API
  slug: oura-app-auth-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-auth-flow-api-openapi.yml
- filename: oura-app-me-api-openapi.yml
  format: yaml
  label: Oura App Me API
  slug: oura-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-me-api-openapi.yml
- filename: oura-app-xsrf-api-openapi.yml
  format: yaml
  label: Oura App Xsrf API
  slug: oura-app-xsrf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oura-app/openapi/oura-app-xsrf-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@ouraring.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: ouraring.com
  spf: true
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: ouraring.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Oura App Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oura App, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Oura App
provider_slug: oura-app
slug: oura-app-domain-security
source_filename: oura-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ouraring.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ouraring.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@ouraring.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oura-app/security/oura-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Heart Health
- Women's Health
---
