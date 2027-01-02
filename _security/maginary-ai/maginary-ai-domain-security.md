---
api_specs:
- filename: maginary-ai-api-keys-api-openapi.yml
  format: yaml
  label: Maginary API Keys API
  slug: maginary-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-api-keys-api-openapi.yml
- filename: maginary-ai-auth-api-openapi.yml
  format: yaml
  label: Maginary Auth API
  slug: maginary-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-auth-api-openapi.yml
- filename: maginary-ai-checkout-stripe-api-openapi.yml
  format: yaml
  label: Maginary Checkout Stripe API
  slug: maginary-ai-checkout-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-checkout-stripe-api-openapi.yml
- filename: maginary-ai-credit-check-api-openapi.yml
  format: yaml
  label: Maginary Credit Check API
  slug: maginary-ai-credit-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-credit-check-api-openapi.yml
- filename: maginary-ai-credits-config-api-openapi.yml
  format: yaml
  label: Maginary Credits Config API
  slug: maginary-ai-credits-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-credits-config-api-openapi.yml
- filename: maginary-ai-events-api-openapi.yml
  format: yaml
  label: Maginary Events API
  slug: maginary-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-events-api-openapi.yml
- filename: maginary-ai-faqs-api-openapi.yml
  format: yaml
  label: Maginary Faqs API
  slug: maginary-ai-faqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-faqs-api-openapi.yml
- filename: maginary-ai-gens-api-openapi.yml
  format: yaml
  label: Maginary Gens API
  slug: maginary-ai-gens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-gens-api-openapi.yml
- filename: maginary-ai-image-of-the-day-api-openapi.yml
  format: yaml
  label: Maginary Image Of The Day API
  slug: maginary-ai-image-of-the-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-image-of-the-day-api-openapi.yml
- filename: maginary-ai-products-api-openapi.yml
  format: yaml
  label: Maginary Products API
  slug: maginary-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-products-api-openapi.yml
- filename: maginary-ai-profiles-api-openapi.yml
  format: yaml
  label: Maginary Profiles API
  slug: maginary-ai-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-profiles-api-openapi.yml
- filename: maginary-ai-public-api-openapi.yml
  format: yaml
  label: Maginary Public API
  slug: maginary-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-public-api-openapi.yml
- filename: maginary-ai-recipes-api-openapi.yml
  format: yaml
  label: Maginary Recipes API
  slug: maginary-ai-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-recipes-api-openapi.yml
- filename: maginary-ai-reviews-api-openapi.yml
  format: yaml
  label: Maginary Reviews API
  slug: maginary-ai-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-reviews-api-openapi.yml
- filename: maginary-ai-seo-api-openapi.yml
  format: yaml
  label: Maginary Seo API
  slug: maginary-ai-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maginary-ai/openapi/maginary-ai-seo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: maginary.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 04:10:03 2027 GMT
  host: maginary.ai
  hsts: false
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
- cert_expires: Mar 16 18:45:35 2027 GMT
  host: app.maginary.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Maginary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maginary, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Maginary
provider_slug: maginary-ai
slug: maginary-ai-domain-security
source_filename: maginary-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maginary.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:10:03 2027 GMT\n  hsts: false\n- host: app.maginary.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 18:45:35 2027 GMT\n  hsts: false\ndomains:\n- domain: maginary.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maginary-ai/security/maginary-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Generation
- Image Generation
- Video Generation
- Creative Tools
---
