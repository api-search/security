---
api_specs:
- filename: dolthub-branches-api-openapi.yml
  format: yaml
  label: DoltHub Branches API
  slug: dolthub-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dolthub/openapi/dolthub-branches-api-openapi.yml
- filename: dolthub-databases-api-openapi.yml
  format: yaml
  label: DoltHub Databases API
  slug: dolthub-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dolthub/openapi/dolthub-databases-api-openapi.yml
- filename: dolthub-jobs-api-openapi.yml
  format: yaml
  label: DoltHub Jobs API
  slug: dolthub-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dolthub/openapi/dolthub-jobs-api-openapi.yml
- filename: dolthub-operations-api-openapi.yml
  format: yaml
  label: DoltHub Operations API
  slug: dolthub-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dolthub/openapi/dolthub-operations-api-openapi.yml
- filename: dolthub-pull-requests-api-openapi.yml
  format: yaml
  label: DoltHub Pull Requests API
  slug: dolthub-pull-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dolthub/openapi/dolthub-pull-requests-api-openapi.yml
- filename: dolthub-sql-api-openapi.yml
  format: yaml
  label: DoltHub SQL API
  slug: dolthub-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dolthub/openapi/dolthub-sql-api-openapi.yml
- filename: dolthub-tags-api-openapi.yml
  format: yaml
  label: DoltHub Tags API
  slug: dolthub-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dolthub/openapi/dolthub-tags-api-openapi.yml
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
  domain: dolthub.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 13:21:40 2027 GMT
  host: www.dolthub.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 13:21:40 2027 GMT
  host: docs.dolthub.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DoltHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DoltHub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DoltHub
provider_slug: dolthub
slug: dolthub-domain-security
source_filename: dolthub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dolthub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:21:40 2027 GMT\n  hsts: false\n- host: docs.dolthub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:21:40 2027 GMT\n  hsts: false\ndomains:\n- domain: dolthub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dolthub/security/dolthub-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Database
- SQL
- Version Control
- Git for Data
- MySQL
- Developer Tools
---
