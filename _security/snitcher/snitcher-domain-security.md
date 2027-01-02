---
api_specs:
- filename: snitcher-contacts-api-openapi.yml
  format: yaml
  label: Snitcher Contacts API
  slug: snitcher-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-contacts-api-openapi.yml
- filename: snitcher-custom-field-values-api-openapi.yml
  format: yaml
  label: Snitcher Custom Field Values API
  slug: snitcher-custom-field-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-custom-field-values-api-openapi.yml
- filename: snitcher-custom-fields-api-openapi.yml
  format: yaml
  label: Snitcher Custom Fields API
  slug: snitcher-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-custom-fields-api-openapi.yml
- filename: snitcher-organisations-api-openapi.yml
  format: yaml
  label: Snitcher Organisations API
  slug: snitcher-organisations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-organisations-api-openapi.yml
- filename: snitcher-segments-api-openapi.yml
  format: yaml
  label: Snitcher Segments API
  slug: snitcher-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-segments-api-openapi.yml
- filename: snitcher-sessions-api-openapi.yml
  format: yaml
  label: Snitcher Sessions API
  slug: snitcher-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-sessions-api-openapi.yml
- filename: snitcher-user-api-openapi.yml
  format: yaml
  label: Snitcher User API
  slug: snitcher-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-user-api-openapi.yml
- filename: snitcher-workspaces-api-openapi.yml
  format: yaml
  label: Snitcher Workspaces API
  slug: snitcher-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-workspaces-api-openapi.yml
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
  domain: snitcher.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - stripe
hosts:
- cert_expires: Feb 10 02:14:04 2027 GMT
  host: www.snitcher.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 01:02:34 2027 GMT
  host: docs.snitcher.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 18:27:26 2027 GMT
  host: api.snitcher.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Snitcher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snitcher, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Snitcher
provider_slug: snitcher
slug: snitcher-domain-security
source_filename: snitcher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.snitcher.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:14:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.snitcher.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:02:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.snitcher.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 18:27:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: snitcher.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snitcher/security/snitcher-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Visitor Intelligence
- B2B SaaS
- Lead Generation
- Marketing Automation
---
