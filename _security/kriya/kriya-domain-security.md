---
api_specs:
- filename: kriya-buyers-api-openapi.yml
  format: yaml
  label: Kriya Buyers API
  slug: kriya-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kriya/openapi/kriya-buyers-api-openapi.yml
- filename: kriya-onboarding-api-api-openapi.yml
  format: yaml
  label: Kriya Onboarding API
  slug: kriya-onboarding-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kriya/openapi/kriya-onboarding-api-api-openapi.yml
- filename: kriya-onboardingjourney-api-openapi.yml
  format: yaml
  label: Kriya OnboardingJourney API
  slug: kriya-onboardingjourney-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kriya/openapi/kriya-onboardingjourney-api-openapi.yml
- filename: kriya-orders-api-openapi.yml
  format: yaml
  label: Kriya Orders API
  slug: kriya-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kriya/openapi/kriya-orders-api-openapi.yml
- filename: kriya-payments-api-openapi.yml
  format: yaml
  label: Kriya Payments API
  slug: kriya-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kriya/openapi/kriya-payments-api-openapi.yml
- filename: kriya-scenario-api-openapi.yml
  format: yaml
  label: Kriya Scenario API
  slug: kriya-scenario-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kriya/openapi/kriya-scenario-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kriya.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 05:11:19 2027 GMT
  host: www.kriya.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 09:53:45 2027 GMT
  host: docs.kriya.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 08:22:26 2027 GMT
  host: api.kriya.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kriya Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kriya, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kriya
provider_slug: kriya
slug: kriya-domain-security
source_filename: kriya-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kriya.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:11:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.kriya.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:53:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kriya.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:22:26 2027 GMT\n  hsts: null\ndomains:\n- domain: kriya.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kriya/security/kriya-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Payments
- Embedded Finance
- Buy Now Pay Later
- B2B Payments
- Invoice Finance
- Lending
- Working Capital
- Onboarding
- KYC
- United Kingdom
---
