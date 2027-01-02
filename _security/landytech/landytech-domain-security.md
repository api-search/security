---
api_specs:
- filename: landytech-analytics-api-openapi.yml
  format: yaml
  label: Landytech Analytics API
  slug: landytech-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-analytics-api-openapi.yml
- filename: landytech-entity-api-openapi.yml
  format: yaml
  label: Landytech Entity API
  slug: landytech-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-entity-api-openapi.yml
- filename: landytech-position-api-openapi.yml
  format: yaml
  label: Landytech Position API
  slug: landytech-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-position-api-openapi.yml
- filename: landytech-transaction-api-openapi.yml
  format: yaml
  label: Landytech Transaction API
  slug: landytech-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-transaction-api-openapi.yml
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
  domain: landytech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: landytech.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 22:00:15 2027 GMT
  host: www.landytech.com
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
- cert_expires: Jan 25 10:06:06 2027 GMT
  host: docs.landytech.com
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
- cert_expires: Feb 24 13:20:34 2027 GMT
  host: data.api.landytech.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Landytech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landytech, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Landytech
provider_slug: landytech
slug: landytech-domain-security
source_filename: landytech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.landytech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:00:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.landytech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:06:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.api.landytech.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 13:20:34 2027 GMT\n  hsts: null\ndomains:\n- domain: landytech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: landytech.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/landytech/security/landytech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Investment
- Wealth Management
- Asset Aggregation
- Financial Technology
---
