---
api_specs:
- filename: ptpge-org-context-api-openapi.yml
  format: yaml
  label: PTPGE Context API
  slug: ptpge-org-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-context-api-openapi.yml
- filename: ptpge-org-ptpge-api-api-openapi.yml
  format: yaml
  label: PTPGE PTPGE API
  slug: ptpge-org-ptpge-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-ptpge-api-api-openapi.yml
- filename: ptpge-org-schemas-api-openapi.yml
  format: yaml
  label: PTPGE Schemas API
  slug: ptpge-org-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-schemas-api-openapi.yml
- filename: ptpge-org-scheme-api-openapi.yml
  format: yaml
  label: PTPGE Scheme API
  slug: ptpge-org-scheme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-scheme-api-openapi.yml
- filename: ptpge-org-search-index-api-openapi.yml
  format: yaml
  label: PTPGE Search Index API
  slug: ptpge-org-search-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-search-index-api-openapi.yml
- filename: ptpge-org-suppliers-api-openapi.yml
  format: yaml
  label: PTPGE Suppliers API
  slug: ptpge-org-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-suppliers-api-openapi.yml
- filename: ptpge-org-terms-api-openapi.yml
  format: yaml
  label: PTPGE Terms API
  slug: ptpge-org-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-terms-api-openapi.yml
- filename: ptpge-org-version-api-openapi.yml
  format: yaml
  label: PTPGE Version API
  slug: ptpge-org-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptpge-org/openapi/ptpge-org-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ptpge.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 02:57:44 2027 GMT
  host: ptpge.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 05:52:01 2027 GMT
  host: api.ptpge.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PTPGE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PTPGE, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PTPGE
provider_slug: ptpge-org
slug: ptpge-org-domain-security
source_filename: ptpge-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ptpge.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:57:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ptpge.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:52:01 2027 GMT\n  hsts: false\ndomains:\n- domain: ptpge.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ptpge-org/security/ptpge-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Print
- Specification
- Open Data
- Non-Profit
- Multilingual
---
