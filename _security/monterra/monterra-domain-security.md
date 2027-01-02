---
api_specs:
- filename: monterra-auth-api-openapi.yml
  format: yaml
  label: Monterra Auth API
  slug: monterra-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-auth-api-openapi.yml
- filename: monterra-baserow-api-openapi.yml
  format: yaml
  label: Monterra Baserow API
  slug: monterra-baserow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-baserow-api-openapi.yml
- filename: monterra-bridge-api-openapi.yml
  format: yaml
  label: Monterra Bridge API
  slug: monterra-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-bridge-api-openapi.yml
- filename: monterra-drafting-api-openapi.yml
  format: yaml
  label: Monterra Drafting API
  slug: monterra-drafting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-drafting-api-openapi.yml
- filename: monterra-email-api-openapi.yml
  format: yaml
  label: Monterra Email API
  slug: monterra-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-email-api-openapi.yml
- filename: monterra-engineers-api-openapi.yml
  format: yaml
  label: Monterra Engineers API
  slug: monterra-engineers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-engineers-api-openapi.yml
- filename: monterra-health-api-openapi.yml
  format: yaml
  label: Monterra Health API
  slug: monterra-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-health-api-openapi.yml
- filename: monterra-intake-api-openapi.yml
  format: yaml
  label: Monterra Intake API
  slug: monterra-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-intake-api-openapi.yml
- filename: monterra-kodu-api-api-openapi.yml
  format: yaml
  label: Monterra Kodu API
  slug: monterra-kodu-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-kodu-api-api-openapi.yml
- filename: monterra-licensure-api-openapi.yml
  format: yaml
  label: Monterra Licensure API
  slug: monterra-licensure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-licensure-api-openapi.yml
- filename: monterra-projects-api-openapi.yml
  format: yaml
  label: Monterra Projects API
  slug: monterra-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-projects-api-openapi.yml
- filename: monterra-slack-api-openapi.yml
  format: yaml
  label: Monterra Slack API
  slug: monterra-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-slack-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: monterra.ai
  spf: true
hosts:
- cert_expires: Jan 27 09:49:05 2027 GMT
  host: monterra.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Monterra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monterra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Monterra
provider_slug: monterra
slug: monterra-domain-security
source_filename: monterra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monterra.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:49:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: monterra.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monterra/security/monterra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Engineering
- Platform
- Automation
---
