---
api_specs:
- filename: truepic-ai-item-types-api-openapi.yml
  format: yaml
  label: Truepic AI Item Types API
  slug: truepic-ai-item-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-ai-item-types-api-openapi.yml
- filename: truepic-captures-api-openapi.yml
  format: yaml
  label: Truepic Captures API
  slug: truepic-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-captures-api-openapi.yml
- filename: truepic-enrollments-api-openapi.yml
  format: yaml
  label: Truepic Enrollments API
  slug: truepic-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-enrollments-api-openapi.yml
- filename: truepic-general-api-openapi.yml
  format: yaml
  label: Truepic General API
  slug: truepic-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-general-api-openapi.yml
- filename: truepic-inspection-types-api-openapi.yml
  format: yaml
  label: Truepic Inspection Types API
  slug: truepic-inspection-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-inspection-types-api-openapi.yml
- filename: truepic-inspections-api-openapi.yml
  format: yaml
  label: Truepic Inspections API
  slug: truepic-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-inspections-api-openapi.yml
- filename: truepic-landing-pages-api-openapi.yml
  format: yaml
  label: Truepic Landing Pages API
  slug: truepic-landing-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-landing-pages-api-openapi.yml
- filename: truepic-lists-api-openapi.yml
  format: yaml
  label: Truepic Lists API
  slug: truepic-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-lists-api-openapi.yml
- filename: truepic-message-template-sets-api-openapi.yml
  format: yaml
  label: Truepic Message Template Sets API
  slug: truepic-message-template-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-message-template-sets-api-openapi.yml
- filename: truepic-operations-api-openapi.yml
  format: yaml
  label: Truepic Operations API
  slug: truepic-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-operations-api-openapi.yml
- filename: truepic-teams-api-openapi.yml
  format: yaml
  label: Truepic Teams API
  slug: truepic-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-teams-api-openapi.yml
- filename: truepic-text-api-openapi.yml
  format: yaml
  label: Truepic Text API
  slug: truepic-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-text-api-openapi.yml
- filename: truepic-users-api-openapi.yml
  format: yaml
  label: Truepic Users API
  slug: truepic-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-users-api-openapi.yml
- filename: truepic-webhooks-api-openapi.yml
  format: yaml
  label: Truepic Webhooks API
  slug: truepic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-webhooks-api-openapi.yml
- filename: truepic-website-forms-api-openapi.yml
  format: yaml
  label: Truepic Website Forms API
  slug: truepic-website-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-website-forms-api-openapi.yml
- filename: truepic-open-api-api-openapi.yml
  format: yaml
  label: Truepic Open API
  slug: truepic-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-open-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: truepic.com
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
  - dropbox
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Mar  2 10:26:37 2027 GMT
  host: www.truepic.com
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
name: Truepic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Truepic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Truepic
provider_slug: truepic
slug: truepic-domain-security
source_filename: truepic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.truepic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:26:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: truepic.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truepic/security/truepic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Photo Authentication
- Video Authentication
- Virtual Inspections
- Fraud Prevention
- Content Provenance
- Insurance
- Lending
---
