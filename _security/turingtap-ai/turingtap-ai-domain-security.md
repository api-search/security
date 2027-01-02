---
api_specs:
- filename: turingtap-ai-billing-api-openapi.yml
  format: yaml
  label: TuringTap Billing API
  slug: turingtap-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-billing-api-openapi.yml
- filename: turingtap-ai-handoffs-api-openapi.yml
  format: yaml
  label: TuringTap Handoffs API
  slug: turingtap-ai-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-handoffs-api-openapi.yml
- filename: turingtap-ai-health-api-openapi.yml
  format: yaml
  label: TuringTap Health API
  slug: turingtap-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-health-api-openapi.yml
- filename: turingtap-ai-keys-api-openapi.yml
  format: yaml
  label: TuringTap Keys API
  slug: turingtap-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-keys-api-openapi.yml
- filename: turingtap-ai-me-api-openapi.yml
  format: yaml
  label: TuringTap Me API
  slug: turingtap-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-me-api-openapi.yml
- filename: turingtap-ai-push-api-openapi.yml
  format: yaml
  label: TuringTap Push API
  slug: turingtap-ai-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-push-api-openapi.yml
- filename: turingtap-ai-sessions-api-openapi.yml
  format: yaml
  label: TuringTap Sessions API
  slug: turingtap-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-sessions-api-openapi.yml
- filename: turingtap-ai-settings-api-openapi.yml
  format: yaml
  label: TuringTap Settings API
  slug: turingtap-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-settings-api-openapi.yml
- filename: turingtap-ai-stripe-api-openapi.yml
  format: yaml
  label: TuringTap Stripe API
  slug: turingtap-ai-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-stripe-api-openapi.yml
- filename: turingtap-ai-tos-api-openapi.yml
  format: yaml
  label: TuringTap Tos API
  slug: turingtap-ai-tos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-tos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: turingtap.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 12:09:59 2027 GMT
  host: turingtap.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:05:58 2027 GMT
  host: api.turingtap.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TuringTap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TuringTap, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TuringTap
provider_slug: turingtap-ai
slug: turingtap-ai-domain-security
source_filename: turingtap-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turingtap.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 12:09:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.turingtap.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:05:58 2027 GMT\n  hsts: null\ndomains:\n- domain: turingtap.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turingtap-ai/security/turingtap-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Proxy
- Traffic
- Human-in-the-loop
- MITM
---
