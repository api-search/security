---
api_specs:
- filename: qualio-audit-trail-api-openapi.yml
  format: yaml
  label: Qualio Audit Trail API
  slug: qualio-audit-trail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-audit-trail-api-openapi.yml
- filename: qualio-change-management-api-openapi.yml
  format: yaml
  label: Qualio Change Management API
  slug: qualio-change-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-change-management-api-openapi.yml
- filename: qualio-compliance-intelligence-api-openapi.yml
  format: yaml
  label: Qualio Compliance Intelligence API
  slug: qualio-compliance-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-compliance-intelligence-api-openapi.yml
- filename: qualio-design-controls-api-openapi.yml
  format: yaml
  label: Qualio Design Controls API
  slug: qualio-design-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-design-controls-api-openapi.yml
- filename: qualio-documents-api-openapi.yml
  format: yaml
  label: Qualio Documents API
  slug: qualio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-documents-api-openapi.yml
- filename: qualio-events-api-openapi.yml
  format: yaml
  label: Qualio Events API
  slug: qualio-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-events-api-openapi.yml
- filename: qualio-resource-library-api-openapi.yml
  format: yaml
  label: Qualio Resource Library API
  slug: qualio-resource-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-resource-library-api-openapi.yml
- filename: qualio-suppliers-api-openapi.yml
  format: yaml
  label: Qualio Suppliers API
  slug: qualio-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-suppliers-api-openapi.yml
- filename: qualio-tags-api-openapi.yml
  format: yaml
  label: Qualio Tags API
  slug: qualio-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-tags-api-openapi.yml
- filename: qualio-training-api-openapi.yml
  format: yaml
  label: Qualio Training API
  slug: qualio-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-training-api-openapi.yml
- filename: qualio-user-management-api-openapi.yml
  format: yaml
  label: Qualio User Management API
  slug: qualio-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualio/openapi/qualio-user-management-api-openapi.yml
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
  domain: qualio.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - notion
  - openai
hosts:
- cert_expires: Mar 15 04:24:50 2027 GMT
  host: qualio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: developer-portal.qualio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  3 10:30:34 2027 GMT
  host: api.qualio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qualio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qualio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qualio
provider_slug: qualio
slug: qualio-domain-security
source_filename: qualio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qualio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 04:24:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer-portal.qualio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: false\n- host: api.qualio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 10:30:34 2027 GMT\n  hsts: null\ndomains:\n- domain: qualio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - notion\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/qualio/security/qualio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Quality Management
- Life Sciences
- Compliance
- Document Control
- Regulatory
- Medical Devices
---
