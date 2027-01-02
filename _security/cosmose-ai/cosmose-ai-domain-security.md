---
api_specs:
- filename: cosmose-ai-contact-form-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Contact Form Controller API
  slug: cosmose-ai-contact-form-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-contact-form-controller-api-openapi.yml
- filename: cosmose-ai-crucible-token-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Crucible Token Controller API
  slug: cosmose-ai-crucible-token-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-crucible-token-controller-api-openapi.yml
- filename: cosmose-ai-forget-me-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Forget Me Controller API
  slug: cosmose-ai-forget-me-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-forget-me-controller-api-openapi.yml
- filename: cosmose-ai-invitation-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Invitation Controller API
  slug: cosmose-ai-invitation-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-invitation-controller-api-openapi.yml
- filename: cosmose-ai-kkn-onboarding-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Kkn Onboarding Controller API
  slug: cosmose-ai-kkn-onboarding-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-kkn-onboarding-controller-api-openapi.yml
- filename: cosmose-ai-learn-to-code-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Learn To Code Controller API
  slug: cosmose-ai-learn-to-code-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-learn-to-code-controller-api-openapi.yml
- filename: cosmose-ai-merchant-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Merchant Controller API
  slug: cosmose-ai-merchant-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-merchant-controller-api-openapi.yml
- filename: cosmose-ai-newsletter-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Newsletter Controller API
  slug: cosmose-ai-newsletter-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-newsletter-controller-api-openapi.yml
- filename: cosmose-ai-onboarding-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Onboarding Controller API
  slug: cosmose-ai-onboarding-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-onboarding-controller-api-openapi.yml
- filename: cosmose-ai-registration-admin-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Registration Admin Controller API
  slug: cosmose-ai-registration-admin-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-registration-admin-controller-api-openapi.yml
- filename: cosmose-ai-registration-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Registration Controller API
  slug: cosmose-ai-registration-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-registration-controller-api-openapi.yml
- filename: cosmose-ai-school-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI School Controller API
  slug: cosmose-ai-school-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-school-controller-api-openapi.yml
- filename: cosmose-ai-token-controller-api-openapi.yml
  format: yaml
  label: Cosmose AI Token Controller API
  slug: cosmose-ai-token-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmose-ai/openapi/cosmose-ai-token-controller-api-openapi.yml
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
  domain: cosmose.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cosmose.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - twilio
hosts:
- cert_expires: May  3 23:59:59 2027 GMT
  host: cosmose.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:45:21 2027 GMT
  host: api.sg.cosmose.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cosmose AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cosmose AI, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cosmose AI
provider_slug: cosmose-ai
slug: cosmose-ai-domain-security
source_filename: cosmose-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cosmose.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: false\n- host: api.sg.cosmose.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:45:21 2027 GMT\n  hsts: null\ndomains:\n- domain: cosmose.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cosmose.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cosmose-ai/security/cosmose-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Retail Intelligence
- Offline Analytics
- Location Intelligence
- AdTech
- Consumer Behavior
- Shopper Analytics
- Mobile SDK
- Advertising
- Artificial Intelligence
- Singapore
---
