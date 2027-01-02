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
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pidgeon.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 23:22:33 2027 GMT
  host: pidgeon.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pidgeon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pidgeon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pidgeon
provider_slug: pidgeon-ai
slug: pidgeon-ai-domain-security
source_filename: pidgeon-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pidgeon.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:22:33 2027 GMT\n  hsts: null\ndomains:\n- domain: pidgeon.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pidgeon-ai/security/pidgeon-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Email
- Inbox
- Platform
---
