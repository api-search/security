---
api_specs:
- filename: blend-mortgage-borrowers-parties-api-openapi.yml
  format: yaml
  label: Blend Borrowers & Parties API
  slug: blend-mortgage-borrowers-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-borrowers-parties-api-openapi.yml
- filename: blend-mortgage-closings-esignature-api-openapi.yml
  format: yaml
  label: Blend Closings & eSignature API
  slug: blend-mortgage-closings-esignature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-closings-esignature-api-openapi.yml
- filename: blend-mortgage-consumer-lending-deposit-api-openapi.yml
  format: yaml
  label: Blend Consumer Lending & Deposit API
  slug: blend-mortgage-consumer-lending-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-consumer-lending-deposit-api-openapi.yml
- filename: blend-mortgage-documents-disclosures-api-openapi.yml
  format: yaml
  label: Blend Documents & Disclosures API
  slug: blend-mortgage-documents-disclosures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-documents-disclosures-api-openapi.yml
- filename: blend-mortgage-events-webhooks-api-openapi.yml
  format: yaml
  label: Blend Events & Webhooks API
  slug: blend-mortgage-events-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-events-webhooks-api-openapi.yml
- filename: blend-mortgage-follow-ups-api-openapi.yml
  format: yaml
  label: Blend Follow-ups API
  slug: blend-mortgage-follow-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-follow-ups-api-openapi.yml
- filename: blend-mortgage-home-lending-applications-api-openapi.yml
  format: yaml
  label: Blend Home Lending Applications API
  slug: blend-mortgage-home-lending-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-home-lending-applications-api-openapi.yml
- filename: blend-mortgage-lenders-assignments-api-openapi.yml
  format: yaml
  label: Blend Lenders & Assignments API
  slug: blend-mortgage-lenders-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-lenders-assignments-api-openapi.yml
- filename: blend-mortgage-products-pricing-api-openapi.yml
  format: yaml
  label: Blend Products & Pricing API
  slug: blend-mortgage-products-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-products-pricing-api-openapi.yml
- filename: blend-mortgage-reporting-api-openapi.yml
  format: yaml
  label: Blend Reporting API
  slug: blend-mortgage-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend-mortgage/openapi/blend-mortgage-reporting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blend.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blendlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - microsoft
hosts:
- cert_expires: Dec 31 20:56:51 2026 GMT
  host: blend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 30 13:50:16 2027 GMT
  host: developers.blend.com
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
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.blendlabs.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blend, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Blend
provider_slug: blend-mortgage
slug: blend-mortgage-domain-security
source_filename: blend-mortgage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 31 20:56:51 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.blend.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 13:50:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.blendlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: blend.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: blendlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blend-mortgage/security/blend-mortgage-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Digital Lending
- Mortgage
- Consumer Lending
- Account Opening
- Fintech
- Loan Origination
- Banking
- Financial Services
---
