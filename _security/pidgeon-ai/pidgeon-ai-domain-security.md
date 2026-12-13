---
api_specs:
- filename: pidgeon-ai-auth-api-openapi.yml
  format: yaml
  label: Pidgeon Auth API
  slug: pidgeon-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-auth-api-openapi.yml
- filename: pidgeon-ai-bouncer-api-openapi.yml
  format: yaml
  label: Pidgeon Bouncer API
  slug: pidgeon-ai-bouncer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-bouncer-api-openapi.yml
- filename: pidgeon-ai-email-api-openapi.yml
  format: yaml
  label: Pidgeon Email API
  slug: pidgeon-ai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-email-api-openapi.yml
- filename: pidgeon-ai-passport-api-openapi.yml
  format: yaml
  label: Pidgeon Passport API
  slug: pidgeon-ai-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-passport-api-openapi.yml
- filename: pidgeon-ai-platform-api-openapi.yml
  format: yaml
  label: Pidgeon Platform API
  slug: pidgeon-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-platform-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pidgeon.ai
  spf: true
hosts:
- cert_expires: Feb  8 23:22:33 2027 GMT
  host: pidgeon.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pidgeon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pidgeon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pidgeon
provider_slug: pidgeon-ai
slug: pidgeon-ai-domain-security
source_filename: pidgeon-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pidgeon.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:22:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pidgeon.ai\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pidgeon-ai/security/pidgeon-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Email
- Inbox
- Platform
---
