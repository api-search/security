---
api_specs:
- filename: minubo-auth-api-openapi.yml
  format: yaml
  label: Minubo Auth API
  slug: minubo-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minubo/openapi/minubo-auth-api-openapi.yml
- filename: minubo-data-api-openapi.yml
  format: yaml
  label: Minubo Data API
  slug: minubo-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minubo/openapi/minubo-data-api-openapi.yml
- filename: minubo-etl-api-openapi.yml
  format: yaml
  label: Minubo ETL API
  slug: minubo-etl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minubo/openapi/minubo-etl-api-openapi.yml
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
  domain: minubo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
hosts:
- cert_expires: Feb 12 07:30:57 2027 GMT
  host: www.minubo.com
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
- cert_expires: May 25 01:21:40 2027 GMT
  host: api.minubo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Minubo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Minubo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Minubo
provider_slug: minubo
slug: minubo-domain-security
source_filename: minubo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.minubo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:30:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.minubo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 01:21:40 2027 GMT\n  hsts: null\ndomains:\n- domain: minubo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/minubo/security/minubo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Business Intelligence
- Analytics
- Retail
- Data
- ETL
- Reporting
---
