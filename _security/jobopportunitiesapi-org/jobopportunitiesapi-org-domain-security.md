---
api_specs:
- filename: jobopportunitiesapi-org-companies-api-openapi.yml
  format: yaml
  label: Job Opportunities API
  slug: jobopportunitiesapi-org-main-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobopportunitiesapi-org/openapi/jobopportunitiesapi-org-companies-api-openapi.yml
- filename: jobopportunitiesapi-org-jobs-api-openapi.yml
  format: yaml
  label: jobopportunitiesapi-org Jobs API
  slug: jobopportunitiesapi-org-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobopportunitiesapi-org/openapi/jobopportunitiesapi-org-jobs-api-openapi.yml
- filename: jobopportunitiesapi-org-meta-api-openapi.yml
  format: yaml
  label: jobopportunitiesapi-org Meta API
  slug: jobopportunitiesapi-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobopportunitiesapi-org/openapi/jobopportunitiesapi-org-meta-api-openapi.yml
- filename: jobopportunitiesapi-org-public-api-openapi.yml
  format: yaml
  label: jobopportunitiesapi-org Public API
  slug: jobopportunitiesapi-org-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobopportunitiesapi-org/openapi/jobopportunitiesapi-org-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: jobopportunitiesapi.org
    published: true
  dnssec: false
  dnssec_validated: false
  domain: jobopportunitiesapi.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 00:43:21 2027 GMT
  host: jobopportunitiesapi.org
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 21 00:43:21 2027 GMT
  host: api.jobopportunitiesapi.org
  hsts: true
  hsts_max_age: 15552000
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
name: Job Opportunities API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Job Opportunities API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Job Opportunities API
provider_slug: jobopportunitiesapi-org
slug: jobopportunitiesapi-org-domain-security
source_filename: jobopportunitiesapi-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jobopportunitiesapi.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:43:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.jobopportunitiesapi.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:43:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: jobopportunitiesapi.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n\
  \    index:\n    - target: jobopportunitiesapi.org\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/jobopportunitiesapi-org/security/jobopportunitiesapi-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job
- Employment Data
- Data Provenance
- Job Board
- AI Agents
---
