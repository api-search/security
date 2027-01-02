---
api_specs:
- filename: smartmind-file-api-openapi.yml
  format: yaml
  label: SmartMind File API
  slug: smartmind-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmind/openapi/smartmind-file-api-openapi.yml
- filename: smartmind-health-api-openapi.yml
  format: yaml
  label: SmartMind Health API
  slug: smartmind-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmind/openapi/smartmind-health-api-openapi.yml
- filename: smartmind-metric-api-openapi.yml
  format: yaml
  label: SmartMind Metric API
  slug: smartmind-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmind/openapi/smartmind-metric-api-openapi.yml
- filename: smartmind-query-api-openapi.yml
  format: yaml
  label: SmartMind Query API
  slug: smartmind-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmind/openapi/smartmind-query-api-openapi.yml
- filename: smartmind-schema-api-openapi.yml
  format: yaml
  label: SmartMind Schema API
  slug: smartmind-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmind/openapi/smartmind-schema-api-openapi.yml
- filename: smartmind-table-api-openapi.yml
  format: yaml
  label: SmartMind Table API
  slug: smartmind-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmind/openapi/smartmind-table-api-openapi.yml
- filename: smartmind-table-template-api-openapi.yml
  format: yaml
  label: SmartMind Table Template API
  slug: smartmind-table-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmind/openapi/smartmind-table-template-api-openapi.yml
- filename: smartmind-view-api-openapi.yml
  format: yaml
  label: SmartMind View API
  slug: smartmind-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmind/openapi/smartmind-view-api-openapi.yml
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
  domain: smartmind-ai.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  5 14:59:59 2027 GMT
  host: smartmind-ai.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 14:59:59 2027 GMT
  host: www.smartmind-ai.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: thanosql-sdk-python.readthedocs.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SmartMind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartMind, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SmartMind
provider_slug: smartmind
slug: smartmind-domain-security
source_filename: smartmind-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartmind-ai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 14:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.smartmind-ai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 14:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: thanosql-sdk-python.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: smartmind-ai.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartmind/security/smartmind-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Database
- Analytics
- Data
- SQL
- Ontology
- RAG
- Enterprise AI
- Mental Health
- Wellness
- Platform
---
