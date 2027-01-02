---
api_specs:
- filename: toro-crews-api-openapi.yml
  format: yaml
  label: Toro Crews API
  slug: toro-crews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-crews-api-openapi.yml
- filename: toro-customers-api-openapi.yml
  format: yaml
  label: Toro Customers API
  slug: toro-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-customers-api-openapi.yml
- filename: toro-equipment-api-openapi.yml
  format: yaml
  label: Toro Equipment API
  slug: toro-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-equipment-api-openapi.yml
- filename: toro-invoices-api-openapi.yml
  format: yaml
  label: Toro Invoices API
  slug: toro-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-invoices-api-openapi.yml
- filename: toro-irrigation-api-openapi.yml
  format: yaml
  label: Toro Irrigation API
  slug: toro-irrigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-irrigation-api-openapi.yml
- filename: toro-jobs-api-openapi.yml
  format: yaml
  label: Toro Jobs API
  slug: toro-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-jobs-api-openapi.yml
- filename: toro-payments-api-openapi.yml
  format: yaml
  label: Toro Payments API
  slug: toro-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-payments-api-openapi.yml
- filename: toro-reports-api-openapi.yml
  format: yaml
  label: Toro Reports API
  slug: toro-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-reports-api-openapi.yml
- filename: toro-schedules-api-openapi.yml
  format: yaml
  label: Toro Schedules API
  slug: toro-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-schedules-api-openapi.yml
- filename: toro-sensors-api-openapi.yml
  format: yaml
  label: Toro Sensors API
  slug: toro-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-sensors-api-openapi.yml
- filename: toro-zones-api-openapi.yml
  format: yaml
  label: Toro Zones API
  slug: toro-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toro/openapi/toro-zones-api-openapi.yml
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
  domain: thetorocompany.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: toro.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 06:26:29 2027 GMT
  host: www.thetorocompany.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 10:55:55 2027 GMT
  host: www.toro.com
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
- cert_expires: Feb 11 22:43:15 2027 GMT
  host: horizon360.toro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Toro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toro, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Toro
provider_slug: toro
slug: toro-domain-security
source_filename: toro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thetorocompany.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:26:29 2027 GMT\n  hsts: null\n- host: www.toro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 10:55:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: horizon360.toro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:43:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thetorocompany.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: toro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toro/security/toro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Landscaping
- Irrigation
- Golf
- Equipment
- Smart Connected Products
- Fleet Management
- Turf Management
- Fortune 1000
---
