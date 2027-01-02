---
api_specs:
- filename: steadily-account-api-openapi.yml
  format: yaml
  label: Steadily Account API
  slug: steadily-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadily/openapi/steadily-account-api-openapi.yml
- filename: steadily-draft-quote-api-openapi.yml
  format: yaml
  label: Steadily Draft Quote API
  slug: steadily-draft-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadily/openapi/steadily-draft-quote-api-openapi.yml
- filename: steadily-lead-referrals-api-openapi.yml
  format: yaml
  label: Steadily Lead Referrals API
  slug: steadily-lead-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadily/openapi/steadily-lead-referrals-api-openapi.yml
- filename: steadily-lender-api-openapi.yml
  format: yaml
  label: Steadily Lender API
  slug: steadily-lender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadily/openapi/steadily-lender-api-openapi.yml
- filename: steadily-policy-api-openapi.yml
  format: yaml
  label: Steadily Policy API
  slug: steadily-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadily/openapi/steadily-policy-api-openapi.yml
- filename: steadily-quote-estimates-api-openapi.yml
  format: yaml
  label: Steadily Quote Estimates API
  slug: steadily-quote-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadily/openapi/steadily-quote-estimates-api-openapi.yml
- filename: steadily-quote-offer-api-openapi.yml
  format: yaml
  label: Steadily Quote Offer API
  slug: steadily-quote-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadily/openapi/steadily-quote-offer-api-openapi.yml
- filename: steadily-reporting-api-openapi.yml
  format: yaml
  label: Steadily Reporting API
  slug: steadily-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadily/openapi/steadily-reporting-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: steadily.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jan 29 10:50:52 2027 GMT
  host: steadily.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 25 21:17:43 2027 GMT
  host: api.steadily.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Steadily Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Steadily, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Steadily
provider_slug: steadily
slug: steadily-domain-security
source_filename: steadily-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: steadily.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:50:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.steadily.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 21:17:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: steadily.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steadily/security/steadily-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Insurance
- Landlord Insurance
- Insurtech
- Real Estate
- Rental Property
---
