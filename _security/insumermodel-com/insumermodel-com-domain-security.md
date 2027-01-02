---
api_specs:
- filename: insumermodel-com-agent-commerce-protocols-api-openapi.yml
  format: yaml
  label: insumermodel-com Agent Commerce Protocols API
  slug: insumermodel-com-agent-commerce-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-agent-commerce-protocols-api-openapi.yml
- filename: insumermodel-com-agent-onboarding-api-openapi.yml
  format: yaml
  label: insumermodel-com Agent Onboarding API
  slug: insumermodel-com-agent-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-agent-onboarding-api-openapi.yml
- filename: insumermodel-com-discounts-codes-api-openapi.yml
  format: yaml
  label: insumermodel-com Discounts & Codes API
  slug: insumermodel-com-discounts-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-discounts-codes-api-openapi.yml
- filename: insumermodel-com-discovery-api-openapi.yml
  format: yaml
  label: insumermodel-com Discovery API
  slug: insumermodel-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-discovery-api-openapi.yml
- filename: insumermodel-com-keys-billing-api-openapi.yml
  format: yaml
  label: insumermodel-com Keys & Billing API
  slug: insumermodel-com-keys-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-keys-billing-api-openapi.yml
- filename: insumermodel-com-merchant-setup-api-openapi.yml
  format: yaml
  label: insumermodel-com Merchant Setup API
  slug: insumermodel-com-merchant-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-merchant-setup-api-openapi.yml
- filename: insumermodel-com-platform-api-openapi.yml
  format: yaml
  label: insumermodel-com Platform API
  slug: insumermodel-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-platform-api-openapi.yml
- filename: insumermodel-com-point-of-sale-api-openapi.yml
  format: yaml
  label: insumermodel-com Point of Sale API
  slug: insumermodel-com-point-of-sale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-point-of-sale-api-openapi.yml
- filename: insumermodel-com-trust-fact-profiles-api-openapi.yml
  format: yaml
  label: insumermodel-com Trust Fact Profiles API
  slug: insumermodel-com-trust-fact-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-trust-fact-profiles-api-openapi.yml
- filename: insumermodel-com-wallet-auth-api-openapi.yml
  format: yaml
  label: insumermodel-com Wallet Auth API
  slug: insumermodel-com-wallet-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-wallet-auth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: insumermodel.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: insumermodel.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 19 18:11:16 2027 GMT
  host: insumermodel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 15:32:06 2027 GMT
  host: api.insumermodel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: InsumerAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InsumerAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: InsumerAPI
provider_slug: insumermodel-com
slug: insumermodel-com-domain-security
source_filename: insumermodel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insumermodel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 18:11:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.insumermodel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:32:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: insumermodel.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: insumermodel.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/insumermodel-com/security/insumermodel-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Wallet Auth
- Blockchain
- AI Agents
- Condition-Based Access
- Cryptocurrency
- Developer Tools
- x402
---
