---
api_specs:
- filename: blng-user-api-openapi.yml
  format: yaml
  label: BLNG User API
  slug: blng-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-user-api-openapi.yml
- filename: blng-billing-api-openapi.yml
  format: yaml
  label: BLNG Billing API
  slug: blng-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-billing-api-openapi.yml
- filename: blng-chat-prompts-api-openapi.yml
  format: yaml
  label: Blng Chat Prompts API
  slug: blng-chat-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-chat-prompts-api-openapi.yml
- filename: blng-composite-api-openapi.yml
  format: yaml
  label: Blng Composite API
  slug: blng-composite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-composite-api-openapi.yml
- filename: blng-design-journey-api-openapi.yml
  format: yaml
  label: Blng Design Journey API
  slug: blng-design-journey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-design-journey-api-openapi.yml
- filename: blng-invitation-api-openapi.yml
  format: yaml
  label: Blng Invitation API
  slug: blng-invitation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-invitation-api-openapi.yml
- filename: blng-journeys-api-openapi.yml
  format: yaml
  label: Blng Journeys API
  slug: blng-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-journeys-api-openapi.yml
- filename: blng-organization-api-openapi.yml
  format: yaml
  label: Blng Organization API
  slug: blng-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-organization-api-openapi.yml
- filename: blng-prompts-api-openapi.yml
  format: yaml
  label: Blng Prompts API
  slug: blng-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-prompts-api-openapi.yml
- filename: blng-subscription-api-openapi.yml
  format: yaml
  label: Blng Subscription API
  slug: blng-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-subscription-api-openapi.yml
- filename: blng-user-subscription-api-openapi.yml
  format: yaml
  label: Blng User Subscription API
  slug: blng-user-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-user-subscription-api-openapi.yml
- filename: blng-user-tooltip-api-openapi.yml
  format: yaml
  label: Blng User Tooltip API
  slug: blng-user-tooltip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-user-tooltip-api-openapi.yml
- filename: blng-webhook-api-openapi.yml
  format: yaml
  label: Blng Webhook API
  slug: blng-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-webhook-api-openapi.yml
- filename: blng-workspace-api-openapi.yml
  format: yaml
  label: Blng Workspace API
  slug: blng-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-workspace-api-openapi.yml
- filename: blng-user-library-api-openapi.yml
  format: yaml
  label: Blng User Library API
  slug: blng-user-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-user-library-api-openapi.yml
- filename: blng-user-settings-api-openapi.yml
  format: yaml
  label: Blng User Settings API
  slug: blng-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blng/openapi/blng-user-settings-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blng.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 19 18:35:28 2027 GMT
  host: blng.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 01:04:47 2027 GMT
  host: users.blng.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 28 01:04:48 2027 GMT
  host: billing.blng.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blng Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blng, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Blng
provider_slug: blng
slug: blng-domain-security
source_filename: blng-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blng.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 18:35:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: users.blng.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 01:04:47 2027 GMT\n  hsts: null\n- host: billing.blng.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 01:04:48 2027 GMT\n  hsts: null\ndomains:\n- domain: blng.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blng/security/blng-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Jewelry
- Generative AI
- Design
- Creative Tools
- Rendering
- Marketing
- Retail
- 3D Models
- Image Generation
- Workspace
- Billing
- OpenAPI
- AWS Cognito
---
