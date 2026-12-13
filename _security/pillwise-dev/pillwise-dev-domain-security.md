---
api_specs:
- filename: pillwise-dev-cabinet-api-openapi.yml
  format: yaml
  label: Pillwise Cabinet API
  slug: pillwise-dev-cabinet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pillwise-dev/openapi/pillwise-dev-cabinet-api-openapi.yml
- filename: pillwise-dev-index-api-openapi.yml
  format: yaml
  label: Pillwise Index API
  slug: pillwise-dev-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pillwise-dev/openapi/pillwise-dev-index-api-openapi.yml
- filename: pillwise-dev-meta-api-openapi.yml
  format: yaml
  label: Pillwise Meta API
  slug: pillwise-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pillwise-dev/openapi/pillwise-dev-meta-api-openapi.yml
- filename: pillwise-dev-webhooks-api-openapi.yml
  format: yaml
  label: Pillwise Webhooks API
  slug: pillwise-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pillwise-dev/openapi/pillwise-dev-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: true
  domain: pillwise.dev
  spf: true
hosts:
- cert_expires: Jan 14 22:17:41 2027 GMT
  host: pillwise.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pillwise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pillwise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pillwise
provider_slug: pillwise-dev
slug: pillwise-dev-domain-security
source_filename: pillwise-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pillwise.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 22:17:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pillwise.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pillwise-dev/security/pillwise-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Health
- Medication
- Lookup
- Healthcare
---
