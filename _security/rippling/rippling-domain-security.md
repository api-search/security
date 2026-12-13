---
api_specs:
- filename: rippling-webhooks-asyncapi.yml
  format: yaml
  label: Rippling Webhooks API
  slug: rippling-webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/rippling/asyncapi/rippling-webhooks-asyncapi.yml
- filename: rippling-platform-api-openapi.yml
  format: yaml
  label: Rippling Platform API
  slug: rippling-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippling/openapi/rippling-platform-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: rippling.com
  spf: true
hosts:
- cert_expires: Jan 14 12:55:58 2027 GMT
  host: www.rippling.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 14 21:49:59 2027 GMT
  host: api.rippling.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rippling Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rippling, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Rippling
provider_slug: rippling
slug: rippling-domain-security
source_filename: rippling-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rippling.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 12:55:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.rippling.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 21:49:59 2027 GMT\n  hsts: null\ndomains:\n- domain: rippling.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rippling/security/rippling-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Human Resources
- HCM
- Payroll
- IT
- Identity
- SCIM
- Devices
- Spend Management
- Identity Federation
---
