---
api_specs:
- filename: elayne-dev-api-openapi.yml
  format: yaml
  label: Elayne Dev API
  slug: elayne-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-dev-api-openapi.yml
- filename: elayne-jobs-api-openapi.yml
  format: yaml
  label: Elayne Jobs API
  slug: elayne-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-jobs-api-openapi.yml
- filename: elayne-system-api-openapi.yml
  format: yaml
  label: Elayne System API
  slug: elayne-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-system-api-openapi.yml
- filename: elayne-webhooks-api-openapi.yml
  format: yaml
  label: Elayne Webhooks API
  slug: elayne-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: elayne.com
  spf: true
hosts:
- cert_expires: Mar  6 06:18:18 2027 GMT
  host: www.elayne.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elayne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elayne, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elayne
provider_slug: elayne
slug: elayne-domain-security
source_filename: elayne-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elayne.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:18:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elayne.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elayne/security/elayne-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Estate Settlement
- Probate
- Legal Technology
- Fintech
- Asset Search
- Consumer Services
---
