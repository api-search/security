---
api_specs:
- filename: secureai-one-approvals-api-openapi.yml
  format: yaml
  label: Secure AI Approvals API
  slug: secureai-one-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-approvals-api-openapi.yml
- filename: secureai-one-audit-api-openapi.yml
  format: yaml
  label: Secure AI Audit API
  slug: secureai-one-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-audit-api-openapi.yml
- filename: secureai-one-feedback-api-openapi.yml
  format: yaml
  label: Secure AI Feedback API
  slug: secureai-one-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-feedback-api-openapi.yml
- filename: secureai-one-gateway-api-openapi.yml
  format: yaml
  label: Secure AI Gateway API
  slug: secureai-one-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-gateway-api-openapi.yml
- filename: secureai-one-inspect-api-openapi.yml
  format: yaml
  label: Secure AI Inspect API
  slug: secureai-one-inspect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-inspect-api-openapi.yml
- filename: secureai-one-policy-api-openapi.yml
  format: yaml
  label: Secure AI Policy API
  slug: secureai-one-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-policy-api-openapi.yml
- filename: secureai-one-proxy-api-openapi.yml
  format: yaml
  label: Secure AI Proxy API
  slug: secureai-one-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-proxy-api-openapi.yml
- filename: secureai-one-redact-api-openapi.yml
  format: yaml
  label: Secure AI Redact API
  slug: secureai-one-redact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-redact-api-openapi.yml
- filename: secureai-one-restore-api-openapi.yml
  format: yaml
  label: Secure AI Restore API
  slug: secureai-one-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-restore-api-openapi.yml
- filename: secureai-one-sealed-api-openapi.yml
  format: yaml
  label: Secure AI Sealed API
  slug: secureai-one-sealed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-sealed-api-openapi.yml
- filename: secureai-one-usage-api-openapi.yml
  format: yaml
  label: Secure AI Usage API
  slug: secureai-one-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-usage-api-openapi.yml
- filename: secureai-one-chat-completions-api-openapi.yml
  format: yaml
  label: Secure AI Chat Completions API
  slug: secureai-one-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: secureai.one
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  9 21:26:20 2027 GMT
  host: secureai.one
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Secure AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Secure AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Secure AI
provider_slug: secureai-one
slug: secureai-one-domain-security
source_filename: secureai-one-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secureai.one\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:26:20 2027 GMT\n  hsts: null\ndomains:\n- domain: secureai.one\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secureai-one/security/secureai-one-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Private Search
- Artificial Intelligence
- Privacy
- Encryption
- Search Engines
---
