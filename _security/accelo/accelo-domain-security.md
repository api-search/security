---
api_specs:
- filename: accelo-activities-api-openapi.yml
  format: yaml
  label: Accelo Activities API
  slug: accelo-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelo/openapi/accelo-activities-api-openapi.yml
- filename: accelo-companies-api-openapi.yml
  format: yaml
  label: Accelo Companies API
  slug: accelo-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelo/openapi/accelo-companies-api-openapi.yml
- filename: accelo-contacts-api-openapi.yml
  format: yaml
  label: Accelo Contacts API
  slug: accelo-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelo/openapi/accelo-contacts-api-openapi.yml
- filename: accelo-issues-api-openapi.yml
  format: yaml
  label: Accelo Issues API
  slug: accelo-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelo/openapi/accelo-issues-api-openapi.yml
- filename: accelo-jobs-api-openapi.yml
  format: yaml
  label: Accelo Jobs API
  slug: accelo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelo/openapi/accelo-jobs-api-openapi.yml
- filename: accelo-tasks-api-openapi.yml
  format: yaml
  label: Accelo Tasks API
  slug: accelo-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelo/openapi/accelo-tasks-api-openapi.yml
- filename: accelo-oauth-api-openapi.yml
  format: yaml
  label: Accelo O Auth API
  slug: accelo-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accelo/openapi/accelo-oauth-api-openapi.yml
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
  domain: accelo.com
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
  - hubspot
hosts:
- cert_expires: Jan 25 05:37:56 2027 GMT
  host: www.accelo.com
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
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: api.accelo.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Accelo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Accelo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Accelo
provider_slug: accelo
slug: accelo-domain-security
source_filename: accelo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.accelo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:37:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.accelo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: accelo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accelo/security/accelo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Professional Services Automation
- Project Management
- CRM
- Time Tracking
- Invoicing
- Service Operations
---
