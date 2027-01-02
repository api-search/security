---
api_specs:
- filename: attune-account-api-openapi.yml
  format: yaml
  label: Attune Account API
  slug: attune-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attune/openapi/attune-account-api-openapi.yml
- filename: attune-system-api-openapi.yml
  format: yaml
  label: Attune System API
  slug: attune-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attune/openapi/attune-system-api-openapi.yml
- filename: attune-tenant-api-openapi.yml
  format: yaml
  label: Attune Tenant API
  slug: attune-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attune/openapi/attune-tenant-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: attune.inc
  spf: false
hosts:
- cert_expires: Jan 25 18:41:45 2027 GMT
  host: attune.inc
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 19 21:19:46 2027 GMT
  host: tidegate.attune.inc
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Attune Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Attune, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Attune
provider_slug: attune
slug: attune-domain-security
source_filename: attune-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: attune.inc\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:41:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: tidegate.attune.inc\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 19 21:19:46 2027 GMT\n  hsts: false\ndomains:\n- domain: attune.inc\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/attune/security/attune-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Real Estate
- API Spend Management
- Usage-Based Billing
- Budgets
- Open Source
---
