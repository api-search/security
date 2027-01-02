---
api_specs:
- filename: justbacked-com-applications-api-openapi.yml
  format: yaml
  label: JustBacked Applications API
  slug: justbacked-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-applications-api-openapi.yml
- filename: justbacked-com-companies-api-openapi.yml
  format: yaml
  label: JustBacked Companies API
  slug: justbacked-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-companies-api-openapi.yml
- filename: justbacked-com-jobs-api-openapi.yml
  format: yaml
  label: JustBacked Jobs API
  slug: justbacked-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-jobs-api-openapi.yml
- filename: justbacked-com-lists-api-openapi.yml
  format: yaml
  label: JustBacked Lists API
  slug: justbacked-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-lists-api-openapi.yml
- filename: justbacked-com-me-api-openapi.yml
  format: yaml
  label: JustBacked Me API
  slug: justbacked-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-me-api-openapi.yml
- filename: justbacked-com-saved-searches-api-openapi.yml
  format: yaml
  label: JustBacked Saved Searches API
  slug: justbacked-com-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-saved-searches-api-openapi.yml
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
  domain: justbacked.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 17:31:28 2027 GMT
  host: justbacked.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: JustBacked Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JustBacked, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: JustBacked
provider_slug: justbacked-com
slug: justbacked-com-domain-security
source_filename: justbacked-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: justbacked.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:31:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: justbacked.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/justbacked-com/security/justbacked-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Job
- Startups
- Hiring
- Venture
---
