---
api_specs:
- filename: teambridge-collections-unified-api-api-openapi.yml
  format: yaml
  label: Teambridge Collections (Unified API) API
  slug: teambridge-collections-unified-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-collections-unified-api-api-openapi.yml
- filename: teambridge-documents-api-openapi.yml
  format: yaml
  label: Teambridge Documents API
  slug: teambridge-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-documents-api-openapi.yml
- filename: teambridge-mappings-api-openapi.yml
  format: yaml
  label: Teambridge Mappings API
  slug: teambridge-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-mappings-api-openapi.yml
- filename: teambridge-utilities-api-openapi.yml
  format: yaml
  label: Teambridge Utilities API
  slug: teambridge-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-utilities-api-openapi.yml
- filename: teambridge-teambridge-external-api-api-openapi.yml
  format: yaml
  label: Teambridge External API
  slug: teambridge-teambridge-external-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-teambridge-external-api-api-openapi.yml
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
  domain: teambridge.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Mar 10 13:55:32 2027 GMT
  host: teambridge.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 14:48:16 2027 GMT
  host: docs.teambridge.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 00:05:09 2027 GMT
  host: open-api.teambridge.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Teambridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teambridge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Teambridge
provider_slug: teambridge
slug: teambridge-domain-security
source_filename: teambridge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teambridge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 13:55:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.teambridge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 14:48:16 2027 GMT\n  hsts: false\n- host: open-api.teambridge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 26 00:05:09 2027 GMT\n  hsts: null\ndomains:\n- domain: teambridge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teambridge/security/teambridge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Workforce Management
- Scheduling
- Time Tracking
- Payroll
- Human Resources
- Frontline
- Webhook
---
