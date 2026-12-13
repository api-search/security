---
api_specs:
- filename: suki-ai-ambient-content-api-openapi.yml
  format: yaml
  label: Suki AI Ambient Content API
  slug: suki-ai-ambient-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-ambient-content-api-openapi.yml
- filename: suki-ai-ambient-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Ambient Sessions API
  slug: suki-ai-ambient-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-ambient-sessions-api-openapi.yml
- filename: suki-ai-authentication-api-openapi.yml
  format: yaml
  label: Suki AI Authentication API
  slug: suki-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-authentication-api-openapi.yml
- filename: suki-ai-form-filling-content-api-openapi.yml
  format: yaml
  label: Suki AI Form Filling Content API
  slug: suki-ai-form-filling-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-form-filling-content-api-openapi.yml
- filename: suki-ai-form-filling-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Form Filling Sessions API
  slug: suki-ai-form-filling-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-form-filling-sessions-api-openapi.yml
- filename: suki-ai-info-api-openapi.yml
  format: yaml
  label: Suki AI Info API
  slug: suki-ai-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-info-api-openapi.yml
- filename: suki-ai-notifications-api-openapi.yml
  format: yaml
  label: Suki AI Notifications API
  slug: suki-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-notifications-api-openapi.yml
- filename: suki-ai-user-preferences-api-openapi.yml
  format: yaml
  label: Suki AI User Preferences API
  slug: suki-ai-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-user-preferences-api-openapi.yml
- filename: suki-ai-preferences-api-openapi.yml
  format: yaml
  label: Suki AI Preferences API
  slug: suki-ai-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-preferences-api-openapi.yml
- filename: suki-ai-templates-api-openapi.yml
  format: yaml
  label: Suki AI Templates API
  slug: suki-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-templates-api-openapi.yml
- filename: suki-ai-content-api-openapi.yml
  format: yaml
  label: Suki AI Content API
  slug: suki-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-content-api-openapi.yml
- filename: suki-ai-feedback-api-openapi.yml
  format: yaml
  label: Suki AI Feedback API
  slug: suki-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-feedback-api-openapi.yml
- filename: suki-ai-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Sessions API
  slug: suki-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-sessions-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: suki.ai
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: suki-stage.com
  spf: false
hosts:
- cert_expires: Jan 17 05:53:39 2027 GMT
  host: www.suki.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 11 12:31:31 2027 GMT
  host: developer.suki.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 10 11:42:53 2027 GMT
  host: sdp.suki-stage.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Suki AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suki AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Suki AI
provider_slug: suki-ai
slug: suki-ai-domain-security
source_filename: suki-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.suki.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 05:53:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.suki.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 12:31:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sdp.suki-stage.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 11:42:53 2027 GMT\n  hsts: null\ndomains:\n- domain: suki.ai\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: suki-stage.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suki-ai/security/suki-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- Ambient AI
- Clinical Documentation
- Voice AI
- Speech Recognition
- EHR Integration
- SDK
- Dictation
- Real-Time
---
