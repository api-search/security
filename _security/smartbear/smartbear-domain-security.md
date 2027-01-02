---
api_specs:
- filename: smartbear-domains-api-openapi.yml
  format: yaml
  label: SmartBear Domains API
  slug: smartbear-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartbear/openapi/smartbear-domains-api-openapi.yml
- filename: smartbear-integrations-api-openapi.yml
  format: yaml
  label: SmartBear Integrations API
  slug: smartbear-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartbear/openapi/smartbear-integrations-api-openapi.yml
- filename: smartbear-organizations-api-openapi.yml
  format: yaml
  label: SmartBear Organizations API
  slug: smartbear-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartbear/openapi/smartbear-organizations-api-openapi.yml
- filename: smartbear-projects-api-openapi.yml
  format: yaml
  label: SmartBear Projects API
  slug: smartbear-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartbear/openapi/smartbear-projects-api-openapi.yml
- filename: smartbear-apis-api-openapi.yml
  format: yaml
  label: SmartBear APIs API
  slug: smartbear-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartbear/openapi/smartbear-apis-api-openapi.yml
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
  domain: smartbear.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - openai
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pactflow.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 13:28:54 2027 GMT
  host: smartbear.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: pactflow.io
  hsts: true
  hsts_max_age: 10368000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 31 03:00:16 2027 GMT
  host: swagger.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SmartBear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartBear, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SmartBear
provider_slug: smartbear
slug: smartbear-domain-security
source_filename: smartbear-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartbear.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:28:54 2027 GMT\n  hsts: false\n- host: pactflow.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10368000\n- host: swagger.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 03:00:16 2027 GMT\n  hsts: false\ndomains:\n- domain: smartbear.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - openai\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: pactflow.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartbear/security/smartbear-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Design
- API Documentation
- API Testing
- Contract Testing
- Developer Tools
- Governance
- Monitoring
- Platform
- Testing
---
