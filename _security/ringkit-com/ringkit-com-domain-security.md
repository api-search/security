---
api_specs:
- filename: ringkit-com-agents-api-openapi.yml
  format: yaml
  label: RingKit Agents API
  slug: ringkit-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-agents-api-openapi.yml
- filename: ringkit-com-api-keys-api-openapi.yml
  format: yaml
  label: RingKit API Keys API
  slug: ringkit-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-api-keys-api-openapi.yml
- filename: ringkit-com-auth-api-openapi.yml
  format: yaml
  label: RingKit Auth API
  slug: ringkit-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-auth-api-openapi.yml
- filename: ringkit-com-blog-operator-api-openapi.yml
  format: yaml
  label: RingKit Blog (operator) API
  slug: ringkit-com-blog-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-blog-operator-api-openapi.yml
- filename: ringkit-com-businesses-api-openapi.yml
  format: yaml
  label: RingKit Businesses API
  slug: ringkit-com-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-businesses-api-openapi.yml
- filename: ringkit-com-calls-api-openapi.yml
  format: yaml
  label: RingKit Calls API
  slug: ringkit-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-calls-api-openapi.yml
- filename: ringkit-com-destinations-api-openapi.yml
  format: yaml
  label: RingKit Destinations API
  slug: ringkit-com-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-destinations-api-openapi.yml
- filename: ringkit-com-feedback-api-openapi.yml
  format: yaml
  label: RingKit Feedback API
  slug: ringkit-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-feedback-api-openapi.yml
- filename: ringkit-com-knowledge-api-openapi.yml
  format: yaml
  label: RingKit Knowledge API
  slug: ringkit-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-knowledge-api-openapi.yml
- filename: ringkit-com-numbers-api-openapi.yml
  format: yaml
  label: RingKit Numbers API
  slug: ringkit-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-numbers-api-openapi.yml
- filename: ringkit-com-onboarding-api-openapi.yml
  format: yaml
  label: RingKit Onboarding API
  slug: ringkit-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-onboarding-api-openapi.yml
- filename: ringkit-com-routing-api-openapi.yml
  format: yaml
  label: RingKit Routing API
  slug: ringkit-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-routing-api-openapi.yml
- filename: ringkit-com-setup-chat-api-openapi.yml
  format: yaml
  label: RingKit Setup Chat API
  slug: ringkit-com-setup-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-setup-chat-api-openapi.yml
- filename: ringkit-com-voices-api-openapi.yml
  format: yaml
  label: RingKit Voices API
  slug: ringkit-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-voices-api-openapi.yml
- filename: ringkit-com-wallet-api-openapi.yml
  format: yaml
  label: RingKit Wallet API
  slug: ringkit-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-wallet-api-openapi.yml
- filename: ringkit-com-webhooks-api-openapi.yml
  format: yaml
  label: RingKit Webhooks API
  slug: ringkit-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ringkit.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 18:44:07 2027 GMT
  host: www.ringkit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 18:44:07 2027 GMT
  host: api.ringkit.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RingKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RingKit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RingKit
provider_slug: ringkit-com
slug: ringkit-com-domain-security
source_filename: ringkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ringkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:44:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ringkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:44:07 2027 GMT\n  hsts: null\ndomains:\n- domain: ringkit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ringkit-com/security/ringkit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Receptionist
- Telephony
- Pay-per-minute
---
