---
api_specs:
- filename: latch-access-management-api-openapi.yml
  format: yaml
  label: Latch Access Management API
  slug: latch-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-access-management-api-openapi.yml
- filename: latch-buildings-api-openapi.yml
  format: yaml
  label: Latch Buildings API
  slug: latch-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-buildings-api-openapi.yml
- filename: latch-doors-and-keys-api-openapi.yml
  format: yaml
  label: Latch Doors and Keys API
  slug: latch-doors-and-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-doors-and-keys-api-openapi.yml
- filename: latch-partner-authentication-api-openapi.yml
  format: yaml
  label: Latch Partner Authentication API
  slug: latch-partner-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-partner-authentication-api-openapi.yml
- filename: latch-user-authentication-api-openapi.yml
  format: yaml
  label: Latch User Authentication API
  slug: latch-user-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-user-authentication-api-openapi.yml
- filename: latch-users-api-openapi.yml
  format: yaml
  label: Latch Users API
  slug: latch-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: door.com
  spf: true
hosts:
- cert_expires: Feb 16 19:30:56 2027 GMT
  host: door.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Latch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Latch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Latch
provider_slug: latch
slug: latch-domain-security
source_filename: latch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: door.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:30:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: door.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/latch/security/latch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Smart-Access
- IoT
- Property Management
- Security
---
