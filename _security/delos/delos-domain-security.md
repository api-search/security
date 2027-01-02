---
api_specs:
- filename: delos-actions-api-openapi.yml
  format: yaml
  label: Delos Actions API
  slug: delos-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-actions-api-openapi.yml
- filename: delos-admin-installations-api-openapi.yml
  format: yaml
  label: Delos Admin/installations API
  slug: delos-admin-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-admin-installations-api-openapi.yml
- filename: delos-admin-products-api-openapi.yml
  format: yaml
  label: Delos Admin/products API
  slug: delos-admin-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-admin-products-api-openapi.yml
- filename: delos-admin-products-bundles-api-openapi.yml
  format: yaml
  label: Delos Admin/products Bundles API
  slug: delos-admin-products-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-admin-products-bundles-api-openapi.yml
- filename: delos-admin-users-api-openapi.yml
  format: yaml
  label: Delos Admin/users API
  slug: delos-admin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-admin-users-api-openapi.yml
- filename: delos-global-api-openapi.yml
  format: yaml
  label: Delos Global API
  slug: delos-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-global-api-openapi.yml
- filename: delos-installations-api-openapi.yml
  format: yaml
  label: Delos Installations API
  slug: delos-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-installations-api-openapi.yml
- filename: delos-local-accounts-api-openapi.yml
  format: yaml
  label: Delos Local Accounts API
  slug: delos-local-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-local-accounts-api-openapi.yml
- filename: delos-products-api-openapi.yml
  format: yaml
  label: Delos Products API
  slug: delos-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-products-api-openapi.yml
- filename: delos-sessions-api-openapi.yml
  format: yaml
  label: Delos Sessions API
  slug: delos-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-sessions-api-openapi.yml
- filename: delos-users-api-openapi.yml
  format: yaml
  label: Delos Users API
  slug: delos-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delos/openapi/delos-users-api-openapi.yml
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
  domain: delos.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - dropbox
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wellcube.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 17:10:21 2027 GMT
  host: delos.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 04:53:45 2027 GMT
  host: wellcube.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 13:37:12 2027 GMT
  host: cloud.wellcube.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Delos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delos, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Delos
provider_slug: delos
slug: delos-domain-security
source_filename: delos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: delos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:10:21 2027 GMT\n  hsts: false\n- host: wellcube.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:53:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cloud.wellcube.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 27 13:37:12 2027 GMT\n  hsts: false\ndomains:\n- domain: delos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wellcube.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delos/security/delos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wellness Real Estate
- Indoor Air Quality
- Indoor Environmental Quality
- IoT
- Smart Buildings
- Building Automation
- Air Purification
- Environmental Sensors
- Commercial Real Estate
- Healthy Buildings
- Hospitality
- ESG
---
