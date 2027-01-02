---
api_specs:
- filename: vicem-ai-account-api-openapi.yml
  format: yaml
  label: Vicem Account API
  slug: vicem-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-account-api-openapi.yml
- filename: vicem-ai-invites-api-openapi.yml
  format: yaml
  label: Vicem Invites API
  slug: vicem-ai-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-invites-api-openapi.yml
- filename: vicem-ai-onboarding-api-openapi.yml
  format: yaml
  label: Vicem Onboarding API
  slug: vicem-ai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-onboarding-api-openapi.yml
- filename: vicem-ai-owner-api-openapi.yml
  format: yaml
  label: Vicem Owner API
  slug: vicem-ai-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-owner-api-openapi.yml
- filename: vicem-ai-receipts-api-openapi.yml
  format: yaml
  label: Vicem Receipts API
  slug: vicem-ai-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-receipts-api-openapi.yml
- filename: vicem-ai-settings-api-openapi.yml
  format: yaml
  label: Vicem Settings API
  slug: vicem-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-settings-api-openapi.yml
- filename: vicem-ai-status-api-openapi.yml
  format: yaml
  label: Vicem Status API
  slug: vicem-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-status-api-openapi.yml
- filename: vicem-ai-today-api-openapi.yml
  format: yaml
  label: Vicem Today API
  slug: vicem-ai-today-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-today-api-openapi.yml
- filename: vicem-ai-upgrade-api-openapi.yml
  format: yaml
  label: Vicem Upgrade API
  slug: vicem-ai-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-upgrade-api-openapi.yml
- filename: vicem-ai-voiceprints-api-openapi.yml
  format: yaml
  label: Vicem Voiceprints API
  slug: vicem-ai-voiceprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-voiceprints-api-openapi.yml
- filename: vicem-ai-waitlist-api-openapi.yml
  format: yaml
  label: Vicem Waitlist API
  slug: vicem-ai-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-waitlist-api-openapi.yml
- filename: vicem-ai-webhooks-api-openapi.yml
  format: yaml
  label: Vicem Webhooks API
  slug: vicem-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vicem-ai/openapi/vicem-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "sectigo.com"
  - 0 issuewild ";"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vicem.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 14:32:17 2027 GMT
  host: vicem.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 14:32:17 2027 GMT
  host: api.vicem.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vicem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vicem, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vicem
provider_slug: vicem-ai
slug: vicem-ai-domain-security
source_filename: vicem-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vicem.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:32:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vicem.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:32:17 2027 GMT\n  hsts: null\ndomains:\n- domain: vicem.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \";\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vicem-ai/security/vicem-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Receptionist
- Call Answering
- Phone forwarding
---
