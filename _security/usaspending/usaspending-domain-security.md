---
api_specs:
- filename: usaspending-agency-api-openapi.yml
  format: yaml
  label: USAspending.gov Agency API
  slug: usaspending-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-agency-api-openapi.yml
- filename: usaspending-awards-search-api-openapi.yml
  format: yaml
  label: USAspending.gov Awards Search API
  slug: usaspending-awards-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-awards-search-api-openapi.yml
- filename: usaspending-budget-functions-api-openapi.yml
  format: yaml
  label: USAspending.gov Budget Functions API
  slug: usaspending-budget-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-budget-functions-api-openapi.yml
- filename: usaspending-bulk-download-api-openapi.yml
  format: yaml
  label: USAspending.gov Bulk Download API
  slug: usaspending-bulk-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-bulk-download-api-openapi.yml
- filename: usaspending-disaster-api-openapi.yml
  format: yaml
  label: USAspending.gov Disaster API
  slug: usaspending-disaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-disaster-api-openapi.yml
- filename: usaspending-federal-accounts-api-openapi.yml
  format: yaml
  label: USAspending.gov Federal Accounts API
  slug: usaspending-federal-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-federal-accounts-api-openapi.yml
- filename: usaspending-recipient-api-openapi.yml
  format: yaml
  label: USAspending.gov Recipient API
  slug: usaspending-recipient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-recipient-api-openapi.yml
- filename: usaspending-references-api-openapi.yml
  format: yaml
  label: USAspending.gov References API
  slug: usaspending-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-references-api-openapi.yml
- filename: usaspending-subawards-api-openapi.yml
  format: yaml
  label: USAspending.gov Subawards API
  slug: usaspending-subawards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaspending/openapi/usaspending-subawards-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: usaspending.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 03:46:59 2027 GMT
  host: www.usaspending.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 03:46:59 2027 GMT
  host: api.usaspending.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: USAspending.gov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for USAspending.gov, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: USAspending.gov
provider_slug: usaspending
slug: usaspending-domain-security
source_filename: usaspending-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usaspending.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usaspending.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usaspending.gov\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usaspending/security/usaspending-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Federal Spending
- Open Data
- Contracts
- Grants
- DATA Act
- Transparency
- Public Sector
- Government Data
---
