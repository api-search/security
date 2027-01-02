---
api_specs:
- filename: qotien-fr-d-couverte-api-openapi.yml
  format: yaml
  label: Qotien Découverte API
  slug: qotien-fr-d-couverte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-d-couverte-api-openapi.yml
- filename: qotien-fr-fiscal-api-openapi.yml
  format: yaml
  label: Qotien Fiscal API
  slug: qotien-fr-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-fiscal-api-openapi.yml
- filename: qotien-fr-qotien-api-openapi.yml
  format: yaml
  label: Qotien Qotien API
  slug: qotien-fr-qotien-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-qotien-api-openapi.yml
- filename: qotien-fr-referentiel-api-openapi.yml
  format: yaml
  label: Qotien Referentiel API
  slug: qotien-fr-referentiel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-referentiel-api-openapi.yml
- filename: qotien-fr-retraite-api-openapi.yml
  format: yaml
  label: Qotien Retraite API
  slug: qotien-fr-retraite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-retraite-api-openapi.yml
- filename: qotien-fr-simulateurs-api-openapi.yml
  format: yaml
  label: Qotien Simulateurs API
  slug: qotien-fr-simulateurs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-simulateurs-api-openapi.yml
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
  domain: qotien.fr
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 13:11:01 2027 GMT
  host: qotien.fr
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  4 13:46:12 2027 GMT
  host: app.qotien.fr
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Qotien Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qotien, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Qotien
provider_slug: qotien-fr
slug: qotien-fr-domain-security
source_filename: qotien-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qotien.fr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 13:11:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.qotien.fr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:46:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qotien.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qotien-fr/security/qotien-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Software-as-a-Service
- CGP
- Investment
- Retirement
---
