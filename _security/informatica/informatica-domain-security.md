---
api_specs:
- filename: informatica-authentication-api-openapi.yml
  format: yaml
  label: Informatica Authentication API
  slug: informatica-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-authentication-api-openapi.yml
- filename: informatica-connections-api-openapi.yml
  format: yaml
  label: Informatica Connections API
  slug: informatica-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-connections-api-openapi.yml
- filename: informatica-jobs-api-openapi.yml
  format: yaml
  label: Informatica Jobs API
  slug: informatica-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-jobs-api-openapi.yml
- filename: informatica-mapping-tasks-api-openapi.yml
  format: yaml
  label: Informatica Mapping Tasks API
  slug: informatica-mapping-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-mapping-tasks-api-openapi.yml
- filename: informatica-mappings-api-openapi.yml
  format: yaml
  label: Informatica Mappings API
  slug: informatica-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-mappings-api-openapi.yml
- filename: informatica-schedules-api-openapi.yml
  format: yaml
  label: Informatica Schedules API
  slug: informatica-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-schedules-api-openapi.yml
- filename: informatica-job-api-openapi.yml
  format: yaml
  label: Informatica Job API
  slug: informatica-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-job-api-openapi.yml
- filename: informatica-profile-api-openapi.yml
  format: yaml
  label: Informatica Profile API
  slug: informatica-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-profile-api-openapi.yml
- filename: informatica-profile-results-api-openapi.yml
  format: yaml
  label: Informatica Profile Results API
  slug: informatica-profile-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-profile-results-api-openapi.yml
- filename: informatica-query-api-openapi.yml
  format: yaml
  label: Informatica Query API
  slug: informatica-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-query-api-openapi.yml
- filename: informatica-run-management-api-openapi.yml
  format: yaml
  label: Informatica Run Management API
  slug: informatica-run-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-run-management-api-openapi.yml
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
  domain: informatica.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - stripe
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: www.informatica.com
  hsts: true
  hsts_max_age: 2628000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:57:52 2027 GMT
  host: developer.informatica.com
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
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: docs.informatica.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Informatica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Informatica, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Informatica
provider_slug: informatica
slug: informatica-domain-security
source_filename: informatica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.informatica.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2628000\n- host: developer.informatica.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:57:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.informatica.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: informatica.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/informatica/security/informatica-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Address Verification
- B2B Gateway
- Cloud Services
- Data Governance
- Data Integration
- Data Profiling
- Data Quality
- Enterprise Software
- ETL
- IDMC
- IICS
- Master Data Management
- Reference Data Management
- Data Catalog
---
