---
api_specs:
- filename: kombo-custom-endpoints-api-openapi.yml
  format: yaml
  label: Kombo Custom Endpoints API
  slug: kombo-custom-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kombo/openapi/kombo-custom-endpoints-api-openapi.yml
- filename: kombo-general-api-openapi.yml
  format: yaml
  label: Kombo General API
  slug: kombo-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kombo/openapi/kombo-general-api-openapi.yml
- filename: kombo-kombo-connect-api-openapi.yml
  format: yaml
  label: Kombo Connect API
  slug: kombo-kombo-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kombo/openapi/kombo-kombo-connect-api-openapi.yml
- filename: kombo-unified-ats-api-api-openapi.yml
  format: yaml
  label: Kombo Unified ATS API
  slug: kombo-unified-ats-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kombo/openapi/kombo-unified-ats-api-api-openapi.yml
- filename: kombo-unified-ats-assessment-background-check-api-api-openapi.yml
  format: yaml
  label: Kombo Unified ATS (Assessment & Background Check) API
  slug: kombo-unified-ats-assessment-background-check-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kombo/openapi/kombo-unified-ats-assessment-background-check-api-api-openapi.yml
- filename: kombo-unified-hris-api-api-openapi.yml
  format: yaml
  label: Kombo Unified HRIS API
  slug: kombo-unified-hris-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kombo/openapi/kombo-unified-hris-api-api-openapi.yml
- filename: kombo-unified-lms-api-api-openapi.yml
  format: yaml
  label: Kombo Unified LMS API
  slug: kombo-unified-lms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kombo/openapi/kombo-unified-lms-api-api-openapi.yml
- filename: kombo-ai-apply-api-openapi.yml
  format: yaml
  label: Kombo AI Apply API
  slug: kombo-ai-apply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kombo/openapi/kombo-ai-apply-api-openapi.yml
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
  domain: kombo.dev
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
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Mar 10 10:13:49 2027 GMT
  host: www.kombo.dev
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
- cert_expires: Mar  4 18:00:52 2027 GMT
  host: api.kombo.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:26:18 2027 GMT
  host: api.us.kombo.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kombo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kombo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kombo
provider_slug: kombo
slug: kombo-domain-security
source_filename: kombo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kombo.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:13:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kombo.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:00:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.us.kombo.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:26:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kombo.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kombo/security/kombo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Applicant Tracking
- Embedded iPaaS
- HRIS
- LMS
- Payroll
- Unified API
- Recruiting
- Integration
---
