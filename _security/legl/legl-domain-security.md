---
api_specs:
- filename: legl-business-endpoints-api-openapi.yml
  format: yaml
  label: Legl Business Endpoints API
  slug: legl-business-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-business-endpoints-api-openapi.yml
- filename: legl-business-report-endpoints-api-openapi.yml
  format: yaml
  label: Legl Business Report Endpoints API
  slug: legl-business-report-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-business-report-endpoints-api-openapi.yml
- filename: legl-conflict-checks-api-openapi.yml
  format: yaml
  label: Legl Conflict Checks API
  slug: legl-conflict-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-conflict-checks-api-openapi.yml
- filename: legl-engage-endpoints-api-openapi.yml
  format: yaml
  label: Legl Engage Endpoints API
  slug: legl-engage-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-engage-endpoints-api-openapi.yml
- filename: legl-ongoing-monitoring-api-openapi.yml
  format: yaml
  label: Legl Ongoing Monitoring API
  slug: legl-ongoing-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-ongoing-monitoring-api-openapi.yml
- filename: legl-organisation-api-openapi.yml
  format: yaml
  label: Legl Organisation API
  slug: legl-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-organisation-api-openapi.yml
- filename: legl-pay-endpoints-api-openapi.yml
  format: yaml
  label: Legl Pay Endpoints API
  slug: legl-pay-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-pay-endpoints-api-openapi.yml
- filename: legl-risk-assessment-api-openapi.yml
  format: yaml
  label: Legl Risk Assessment API
  slug: legl-risk-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-risk-assessment-api-openapi.yml
- filename: legl-webhooks-api-openapi.yml
  format: yaml
  label: Legl Webhooks API
  slug: legl-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: legl.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
  - openai
  - postman
hosts:
- cert_expires: Feb  8 17:15:58 2027 GMT
  host: www.legl.com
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
name: Legl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Legl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Legl
provider_slug: legl
slug: legl-domain-security
source_filename: legl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.legl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:15:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: legl.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/legl/security/legl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Legal Technology
- AML Compliance
- Client Onboarding
- Payments
- KYC
- Identity Verification
- Regulated Industries
---
