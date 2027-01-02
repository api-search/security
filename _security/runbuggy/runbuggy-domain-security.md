---
api_specs:
- filename: runbuggy-companies-api-openapi.yml
  format: yaml
  label: RunBuggy Companies API
  slug: runbuggy-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runbuggy/openapi/runbuggy-companies-api-openapi.yml
- filename: runbuggy-orders-api-openapi.yml
  format: yaml
  label: RunBuggy Orders API
  slug: runbuggy-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runbuggy/openapi/runbuggy-orders-api-openapi.yml
- filename: runbuggy-token-api-openapi.yml
  format: yaml
  label: RunBuggy Token API
  slug: runbuggy-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runbuggy/openapi/runbuggy-token-api-openapi.yml
- filename: runbuggy-vehicle-transfer-orders-api-openapi.yml
  format: yaml
  label: RunBuggy Vehicle Transfer Orders API
  slug: runbuggy-vehicle-transfer-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runbuggy/openapi/runbuggy-vehicle-transfer-orders-api-openapi.yml
- filename: runbuggy-webhooks-api-openapi.yml
  format: yaml
  label: RunBuggy Webhooks API
  slug: runbuggy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runbuggy/openapi/runbuggy-webhooks-api-openapi.yml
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
  domain: runbuggy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 23:40:59 2027 GMT
  host: runbuggy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: apps.runbuggy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 12:00:05 2027 GMT
  host: docs.runbuggy.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RunBuggy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RunBuggy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: RunBuggy
provider_slug: runbuggy
slug: runbuggy-domain-security
source_filename: runbuggy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runbuggy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:40:59 2027 GMT\n  hsts: false\n- host: apps.runbuggy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.runbuggy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:00:05 2027 GMT\n  hsts: null\ndomains:\n- domain: runbuggy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runbuggy/security/runbuggy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automotive
- Logistics
- Transportation
- Vehicle Shipping
- Marketplace
- Supply Chain
- Fleet Management
- TMS
- Freight
---
