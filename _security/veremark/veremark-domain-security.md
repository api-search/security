---
api_specs:
- filename: veremark-candidate-api-openapi.yml
  format: yaml
  label: Veremark Candidate API
  slug: veremark-candidate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-candidate-api-openapi.yml
- filename: veremark-check-api-openapi.yml
  format: yaml
  label: Veremark Check API
  slug: veremark-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-check-api-openapi.yml
- filename: veremark-company-api-openapi.yml
  format: yaml
  label: Veremark Company API
  slug: veremark-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-company-api-openapi.yml
- filename: veremark-companysetting-api-openapi.yml
  format: yaml
  label: Veremark Companysetting API
  slug: veremark-companysetting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-companysetting-api-openapi.yml
- filename: veremark-criteria-api-openapi.yml
  format: yaml
  label: Veremark Criteria API
  slug: veremark-criteria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-criteria-api-openapi.yml
- filename: veremark-docs-api-openapi.yml
  format: yaml
  label: Veremark Docs API
  slug: veremark-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-docs-api-openapi.yml
- filename: veremark-document-api-openapi.yml
  format: yaml
  label: Veremark Document API
  slug: veremark-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-document-api-openapi.yml
- filename: veremark-request-api-openapi.yml
  format: yaml
  label: Veremark Request API
  slug: veremark-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-request-api-openapi.yml
- filename: veremark-restricted-api-openapi.yml
  format: yaml
  label: Veremark Restricted API
  slug: veremark-restricted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-restricted-api-openapi.yml
- filename: veremark-user-api-openapi.yml
  format: yaml
  label: Veremark User API
  slug: veremark-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-user-api-openapi.yml
- filename: veremark-webhooks-api-openapi.yml
  format: yaml
  label: Veremark Webhooks API
  slug: veremark-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veremark/openapi/veremark-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: veremark.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 21:12:54 2027 GMT
  host: www.veremark.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Veremark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veremark, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Veremark
provider_slug: veremark
slug: veremark-domain-security
source_filename: veremark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.veremark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:12:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: veremark.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veremark/security/veremark-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Background Checks
- Pre-Employment Screening
- Human Resources
- Hiring
- Identity Verification
- Compliance
---
