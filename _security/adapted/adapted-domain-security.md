---
api_specs:
- filename: adapted-adapted-api-api-openapi.yml
  format: yaml
  label: Adapted Adapted API
  slug: adapted-adapted-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-adapted-api-api-openapi.yml
- filename: adapted-chat-api-openapi.yml
  format: yaml
  label: Adapted Chat API
  slug: adapted-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-chat-api-openapi.yml
- filename: adapted-concierge-api-openapi.yml
  format: yaml
  label: Adapted Concierge API
  slug: adapted-concierge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-concierge-api-openapi.yml
- filename: adapted-exercises-api-openapi.yml
  format: yaml
  label: Adapted Exercises API
  slug: adapted-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-exercises-api-openapi.yml
- filename: adapted-health-api-openapi.yml
  format: yaml
  label: Adapted Health API
  slug: adapted-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-health-api-openapi.yml
- filename: adapted-integrations-api-openapi.yml
  format: yaml
  label: Adapted Integrations API
  slug: adapted-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-integrations-api-openapi.yml
- filename: adapted-jobs-api-openapi.yml
  format: yaml
  label: Adapted Jobs API
  slug: adapted-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-jobs-api-openapi.yml
- filename: adapted-profiles-api-openapi.yml
  format: yaml
  label: Adapted Profiles API
  slug: adapted-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-profiles-api-openapi.yml
- filename: adapted-programs-api-openapi.yml
  format: yaml
  label: Adapted Programs API
  slug: adapted-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-programs-api-openapi.yml
- filename: adapted-sessions-api-openapi.yml
  format: yaml
  label: Adapted Sessions API
  slug: adapted-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-sessions-api-openapi.yml
- filename: adapted-webhooks-api-openapi.yml
  format: yaml
  label: Adapted Webhooks API
  slug: adapted-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-webhooks-api-openapi.yml
- filename: adapted-check-ins-api-openapi.yml
  format: yaml
  label: Adapted Check Ins API
  slug: adapted-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-check-ins-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: adapted.app
  spf: true
hosts:
- cert_expires: Jan  8 18:09:06 2027 GMT
  host: adapted.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Adapted Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adapted, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Adapted
provider_slug: adapted
slug: adapted-domain-security
source_filename: adapted-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adapted.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 18:09:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: adapted.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adapted/security/adapted-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Fitness
- Mobility
- Prehab
---
