---
api_specs:
- filename: monacloud-apps-api-openapi.yml
  format: yaml
  label: The MONA Group Apps API
  slug: monacloud-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-apps-api-openapi.yml
- filename: monacloud-auth-api-openapi.yml
  format: yaml
  label: The MONA Group Auth API
  slug: monacloud-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-auth-api-openapi.yml
- filename: monacloud-billing-api-openapi.yml
  format: yaml
  label: The MONA Group Billing API
  slug: monacloud-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-billing-api-openapi.yml
- filename: monacloud-databases-api-openapi.yml
  format: yaml
  label: The MONA Group Databases API
  slug: monacloud-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-databases-api-openapi.yml
- filename: monacloud-jobs-api-openapi.yml
  format: yaml
  label: The MONA Group Jobs API
  slug: monacloud-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-jobs-api-openapi.yml
- filename: monacloud-lxc-api-openapi.yml
  format: yaml
  label: The MONA Group Lxc API
  slug: monacloud-lxc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-lxc-api-openapi.yml
- filename: monacloud-prices-api-openapi.yml
  format: yaml
  label: The MONA Group Prices API
  slug: monacloud-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-prices-api-openapi.yml
- filename: monacloud-sandbox-api-openapi.yml
  format: yaml
  label: The MONA Group Sandbox API
  slug: monacloud-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-sandbox-api-openapi.yml
- filename: monacloud-services-api-openapi.yml
  format: yaml
  label: The MONA Group Services API
  slug: monacloud-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monacloud/openapi/monacloud-services-api-openapi.yml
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
  domain: monacloud.vn
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vibecloud.vn
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 07:45:04 2027 GMT
  host: monacloud.vn
  hsts: null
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
- cert_expires: Jan 31 07:45:04 2027 GMT
  host: api.monacloud.vn
  hsts: null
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
- host: api.vibecloud.vn
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The MONA Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The MONA Group, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: The MONA Group
provider_slug: monacloud
slug: monacloud-domain-security
source_filename: monacloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monacloud.vn\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 07:45:04 2027 GMT\n  hsts: null\n- host: api.monacloud.vn\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 07:45:04 2027 GMT\n  hsts: null\n- host: api.vibecloud.vn\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: monacloud.vn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: vibecloud.vn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monacloud/security/monacloud-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud
- Hosting
- Developer Tools
- Vietnamese
- Artificial Intelligence
---
