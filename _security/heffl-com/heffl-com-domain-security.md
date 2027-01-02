---
api_specs:
- filename: heffl-com-clients-api-openapi.yml
  format: yaml
  label: Heffl Clients API
  slug: heffl-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heffl-com/openapi/heffl-com-clients-api-openapi.yml
- filename: heffl-com-deals-api-openapi.yml
  format: yaml
  label: Heffl Deals API
  slug: heffl-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heffl-com/openapi/heffl-com-deals-api-openapi.yml
- filename: heffl-com-invoices-api-openapi.yml
  format: yaml
  label: Heffl Invoices API
  slug: heffl-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heffl-com/openapi/heffl-com-invoices-api-openapi.yml
- filename: heffl-com-leads-api-openapi.yml
  format: yaml
  label: Heffl Leads API
  slug: heffl-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heffl-com/openapi/heffl-com-leads-api-openapi.yml
- filename: heffl-com-reference-data-api-openapi.yml
  format: yaml
  label: Heffl Reference Data API
  slug: heffl-com-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heffl-com/openapi/heffl-com-reference-data-api-openapi.yml
- filename: heffl-com-tasks-api-openapi.yml
  format: yaml
  label: Heffl Tasks API
  slug: heffl-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heffl-com/openapi/heffl-com-tasks-api-openapi.yml
- filename: heffl-com-users-api-openapi.yml
  format: yaml
  label: Heffl Users API
  slug: heffl-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heffl-com/openapi/heffl-com-users-api-openapi.yml
- filename: heffl-com-webhooks-api-openapi.yml
  format: yaml
  label: Heffl Webhooks API
  slug: heffl-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heffl-com/openapi/heffl-com-webhooks-api-openapi.yml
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
  domain: heffl.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 19 13:13:40 2027 GMT
  host: heffl.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 00:33:58 2027 GMT
  host: docs.heffl.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 00:33:58 2027 GMT
  host: api.heffl.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Heffl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heffl, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Heffl
provider_slug: heffl-com
slug: heffl-com-domain-security
source_filename: heffl-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heffl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:13:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.heffl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:33:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.heffl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:33:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: heffl.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heffl-com/security/heffl-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Artificial Intelligence
- Small Business
- Inbox
- Automation
---
