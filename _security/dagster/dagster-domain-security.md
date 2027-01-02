---
api_specs:
- filename: dagster-checks-api-openapi.yml
  format: yaml
  label: Dagster Checks API
  slug: dagster-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dagster/openapi/dagster-checks-api-openapi.yml
- filename: dagster-materializations-api-openapi.yml
  format: yaml
  label: Dagster Materializations API
  slug: dagster-materializations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dagster/openapi/dagster-materializations-api-openapi.yml
- filename: dagster-observations-api-openapi.yml
  format: yaml
  label: Dagster Observations API
  slug: dagster-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dagster/openapi/dagster-observations-api-openapi.yml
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
  domain: dagster.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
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
  domain: dagster.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 17:57:34 2027 GMT
  host: www.dagster.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: dagster.cloud
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 18:17:50 2027 GMT
  host: docs.dagster.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dagster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dagster, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dagster
provider_slug: dagster
slug: dagster-domain-security
source_filename: dagster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dagster.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:57:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dagster.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.dagster.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 18:17:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dagster.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n-\
  \ domain: dagster.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dagster/security/dagster-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Engineering
- Data Orchestration
- Data Pipeline
- ETL
- Workflows
- Assets
- GraphQL
---
