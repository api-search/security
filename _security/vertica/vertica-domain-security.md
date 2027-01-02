---
api_specs:
- filename: vertica-health-api-openapi.yml
  format: yaml
  label: Vertica Health API
  slug: vertica-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertica/openapi/vertica-health-api-openapi.yml
- filename: vertica-lifecycle-api-openapi.yml
  format: yaml
  label: Vertica Lifecycle API
  slug: vertica-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertica/openapi/vertica-lifecycle-api-openapi.yml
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
  domain: vertica.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 07:09:54 2027 GMT
  host: www.vertica.com
  hsts: true
  hsts_max_age: 1000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: docs.vertica.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vertica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vertica, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vertica
provider_slug: vertica
slug: vertica-domain-security
source_filename: vertica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vertica.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:09:54 2027 GMT\n  hsts: true\n  hsts_max_age: 1000\n- host: docs.vertica.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: vertica.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vertica/security/vertica-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Analytics Database
- Data Warehouse
- Data Lakehouse
- Columnar Database
- MPP
- In-Database Machine Learning
- SQL
---
