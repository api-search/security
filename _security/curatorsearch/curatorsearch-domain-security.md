---
api_specs:
- filename: curatorsearch-data-api-openapi.yml
  format: yaml
  label: CuratorSearch Data API
  slug: curatorsearch-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curatorsearch/openapi/curatorsearch-data-api-openapi.yml
- filename: curatorsearch-jobs-api-openapi.yml
  format: yaml
  label: CuratorSearch Jobs API
  slug: curatorsearch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curatorsearch/openapi/curatorsearch-jobs-api-openapi.yml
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
  domain: curatorsearch.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 13:22:01 2027 GMT
  host: curatorsearch.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CuratorSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CuratorSearch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CuratorSearch
provider_slug: curatorsearch
slug: curatorsearch-domain-security
source_filename: curatorsearch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: curatorsearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:22:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: curatorsearch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/curatorsearch/security/curatorsearch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agent-Native
- MCP
- OpenAPI
- llms.txt
- Open Data
- Job
- Cultural Heritage
- Museums
- curatorial
- Salary Transparency
- glam
- museum jobs
- Job Board
- Salaries
- Pay Transparency
- Datasets
- RSS
---
