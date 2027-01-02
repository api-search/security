---
api_specs:
- filename: greenspark-account-api-openapi.yml
  format: yaml
  label: Greenspark Account API
  slug: greenspark-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenspark/openapi/greenspark-account-api-openapi.yml
- filename: greenspark-email-api-openapi.yml
  format: yaml
  label: Greenspark Email API
  slug: greenspark-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenspark/openapi/greenspark-email-api-openapi.yml
- filename: greenspark-estimations-api-openapi.yml
  format: yaml
  label: Greenspark Estimations API
  slug: greenspark-estimations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenspark/openapi/greenspark-estimations-api-openapi.yml
- filename: greenspark-impacts-api-openapi.yml
  format: yaml
  label: Greenspark Impacts API
  slug: greenspark-impacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenspark/openapi/greenspark-impacts-api-openapi.yml
- filename: greenspark-projects-api-openapi.yml
  format: yaml
  label: Greenspark Projects API
  slug: greenspark-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenspark/openapi/greenspark-projects-api-openapi.yml
- filename: greenspark-reports-api-openapi.yml
  format: yaml
  label: Greenspark Reports API
  slug: greenspark-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenspark/openapi/greenspark-reports-api-openapi.yml
- filename: greenspark-widgets-api-openapi.yml
  format: yaml
  label: Greenspark Widgets API
  slug: greenspark-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenspark/openapi/greenspark-widgets-api-openapi.yml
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
  domain: getgreenspark.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 25 06:53:47 2027 GMT
  host: www.getgreenspark.com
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
- cert_expires: Feb 14 22:33:31 2027 GMT
  host: docs.getgreenspark.com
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
- cert_expires: Jan 28 02:25:18 2027 GMT
  host: api.getgreenspark.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Greenspark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greenspark, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Greenspark
provider_slug: greenspark
slug: greenspark-domain-security
source_filename: greenspark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getgreenspark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:53:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.getgreenspark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:33:31 2027 GMT\n  hsts: null\n- host: api.getgreenspark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:25:18 2027 GMT\n  hsts: null\ndomains:\n- domain: getgreenspark.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greenspark/security/greenspark-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sustainability
- Carbon Offset
- Climate
- Impact
- Carbon Estimation
- Reporting
- ESG
- Fintech
---
