---
api_specs:
- filename: findefend-com-alerts-api-openapi.yml
  format: yaml
  label: FinDefend Alerts API
  slug: findefend-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findefend-com/openapi/findefend-com-alerts-api-openapi.yml
- filename: findefend-com-export-api-openapi.yml
  format: yaml
  label: FinDefend Export API
  slug: findefend-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findefend-com/openapi/findefend-com-export-api-openapi.yml
- filename: findefend-com-health-api-openapi.yml
  format: yaml
  label: FinDefend Health API
  slug: findefend-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findefend-com/openapi/findefend-com-health-api-openapi.yml
- filename: findefend-com-summary-api-openapi.yml
  format: yaml
  label: FinDefend Summary API
  slug: findefend-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findefend-com/openapi/findefend-com-summary-api-openapi.yml
- filename: findefend-com-vendors-api-openapi.yml
  format: yaml
  label: FinDefend Vendors API
  slug: findefend-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findefend-com/openapi/findefend-com-vendors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: findefend.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 11:45:43 2027 GMT
  host: findefend.com
  hsts: false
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
- cert_expires: Mar  4 11:52:20 2027 GMT
  host: www.findefend.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FinDefend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FinDefend, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: FinDefend
provider_slug: findefend-com
slug: findefend-com-domain-security
source_filename: findefend-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: findefend.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:45:43 2027 GMT\n  hsts: false\n- host: www.findefend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:52:20 2027 GMT\n  hsts: false\ndomains:\n- domain: findefend.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/findefend-com/security/findefend-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Fintech
- Software-as-a-Service
- Subscription Management
- Expense Tracking
- Automation
---
