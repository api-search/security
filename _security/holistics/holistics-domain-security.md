---
api_specs:
- filename: holistics-data-pipeline-api-openapi.yml
  format: yaml
  label: Holistics Data Pipeline API
  slug: holistics-data-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holistics/openapi/holistics-data-pipeline-api-openapi.yml
- filename: holistics-datasets-api-openapi.yml
  format: yaml
  label: Holistics Datasets API
  slug: holistics-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holistics/openapi/holistics-datasets-api-openapi.yml
- filename: holistics-export-api-openapi.yml
  format: yaml
  label: Holistics Export API
  slug: holistics-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holistics/openapi/holistics-export-api-openapi.yml
- filename: holistics-jobs-api-openapi.yml
  format: yaml
  label: Holistics Jobs API
  slug: holistics-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holistics/openapi/holistics-jobs-api-openapi.yml
- filename: holistics-reports-api-openapi.yml
  format: yaml
  label: Holistics Reports API
  slug: holistics-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holistics/openapi/holistics-reports-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: holistics.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 00:34:29 2027 GMT
  host: www.holistics.io
  hsts: false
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
- cert_expires: Feb 13 00:34:29 2027 GMT
  host: docs-v2.holistics.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 13 00:34:29 2027 GMT
  host: secure.holistics.io
  hsts: true
  hsts_max_age: 63072000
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
name: Holistics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Holistics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Holistics
provider_slug: holistics
slug: holistics-domain-security
source_filename: holistics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.holistics.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:34:29 2027 GMT\n  hsts: false\n- host: docs-v2.holistics.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:34:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: secure.holistics.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:34:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: holistics.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/holistics/security/holistics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Business Intelligence
- Analytics
- Self-Service BI
- Data Modeling
- Embedded Analytics
---
