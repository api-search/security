---
api_specs:
- filename: fastgen-openapi-generated.yml
  format: yaml
  label: Fastgen User Management API
  slug: fastgen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgen/openapi/_ae-authored/fastgen-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: fastgen.com
  spf: true
hosts:
- host: fastgen.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fastgen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fastgen, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fastgen
provider_slug: fastgen
slug: fastgen-domain-security
source_filename: fastgen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastgen.com\n  https: false\ndomains:\n- domain: fastgen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastgen/security/fastgen-domain-security.yml
summary_line: DMARC
tags:
- Company
- Low-Code
- API Builder
- Workflow Automation
- Backend as a Service
- PostgreSQL
- Developer Tools
---
