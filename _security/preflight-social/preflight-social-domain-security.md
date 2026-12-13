---
api_specs:
- filename: preflight-social-accounts-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Accounts API
  slug: preflight-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-accounts-api-openapi.yml
- filename: preflight-social-ai-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. AI API
  slug: preflight-social-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-ai-api-openapi.yml
- filename: preflight-social-media-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Media API
  slug: preflight-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-media-api-openapi.yml
- filename: preflight-social-posts-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Posts API
  slug: preflight-social-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-posts-api-openapi.yml
- filename: preflight-social-tags-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Tags API
  slug: preflight-social-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-tags-api-openapi.yml
- filename: preflight-social-targets-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Targets API
  slug: preflight-social-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-targets-api-openapi.yml
- filename: preflight-social-validation-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Validation API
  slug: preflight-social-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-validation-api-openapi.yml
- filename: preflight-social-webhooks-api-openapi.yml
  format: yaml
  label: ADMI ENTERPRISES s.r.o. Webhooks API
  slug: preflight-social-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preflight-social/openapi/preflight-social-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: preflight.social
  spf: true
hosts:
- cert_expires: Feb 17 22:32:44 2027 GMT
  host: preflight.social
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ADMI ENTERPRISES s.r.o. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ADMI ENTERPRISES s.r.o., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ADMI ENTERPRISES s.r.o.
provider_slug: preflight-social
slug: preflight-social-domain-security
source_filename: preflight-social-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: preflight.social\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:32:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: preflight.social\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/preflight-social/security/preflight-social-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Scheduler
- Marketing
- Automation
---
