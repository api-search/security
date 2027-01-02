---
api_specs:
- filename: sumhound-com-actions-api-openapi.yml
  format: yaml
  label: Sumhound Actions API
  slug: sumhound-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-actions-api-openapi.yml
- filename: sumhound-com-ai-visibility-api-openapi.yml
  format: yaml
  label: Sumhound AI Visibility API
  slug: sumhound-com-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-ai-visibility-api-openapi.yml
- filename: sumhound-com-analyze-api-openapi.yml
  format: yaml
  label: Sumhound Analyze API
  slug: sumhound-com-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-analyze-api-openapi.yml
- filename: sumhound-com-briefing-api-openapi.yml
  format: yaml
  label: Sumhound Briefing API
  slug: sumhound-com-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-briefing-api-openapi.yml
- filename: sumhound-com-email-webhooks-api-openapi.yml
  format: yaml
  label: Sumhound Email Webhooks API
  slug: sumhound-com-email-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-email-webhooks-api-openapi.yml
- filename: sumhound-com-healthz-api-openapi.yml
  format: yaml
  label: Sumhound Healthz API
  slug: sumhound-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-healthz-api-openapi.yml
- filename: sumhound-com-intelligence-api-openapi.yml
  format: yaml
  label: Sumhound Intelligence API
  slug: sumhound-com-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-intelligence-api-openapi.yml
- filename: sumhound-com-privacy-api-openapi.yml
  format: yaml
  label: Sumhound Privacy API
  slug: sumhound-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-privacy-api-openapi.yml
- filename: sumhound-com-profiles-api-openapi.yml
  format: yaml
  label: Sumhound Profiles API
  slug: sumhound-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-profiles-api-openapi.yml
- filename: sumhound-com-readyz-api-openapi.yml
  format: yaml
  label: Sumhound Readyz API
  slug: sumhound-com-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-readyz-api-openapi.yml
- filename: sumhound-com-version-api-openapi.yml
  format: yaml
  label: Sumhound Version API
  slug: sumhound-com-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-version-api-openapi.yml
- filename: sumhound-com-waitlist-api-openapi.yml
  format: yaml
  label: Sumhound Waitlist API
  slug: sumhound-com-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumhound-com/openapi/sumhound-com-waitlist-api-openapi.yml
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
  domain: sumhound.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 19:03:18 2027 GMT
  host: sumhound.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sumhound Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sumhound, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Sumhound
provider_slug: sumhound-com
slug: sumhound-com-domain-security
source_filename: sumhound-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sumhound.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:03:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sumhound.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sumhound-com/security/sumhound-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Commerce
- Intelligence
- Payouts
- Platform Changes
- Shopify
- Amazon
- TikTok
---
