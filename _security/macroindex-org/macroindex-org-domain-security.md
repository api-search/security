---
api_specs:
- filename: macroindex-org-auctions-api-openapi.yml
  format: yaml
  label: Macro Index Auctions API
  slug: macroindex-org-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-auctions-api-openapi.yml
- filename: macroindex-org-bank-api-openapi.yml
  format: yaml
  label: Macro Index Bank API
  slug: macroindex-org-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-bank-api-openapi.yml
- filename: macroindex-org-banks-api-openapi.yml
  format: yaml
  label: Macro Index Banks API
  slug: macroindex-org-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-banks-api-openapi.yml
- filename: macroindex-org-corrections-api-openapi.yml
  format: yaml
  label: Macro Index Corrections API
  slug: macroindex-org-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-corrections-api-openapi.yml
- filename: macroindex-org-data-api-openapi.yml
  format: yaml
  label: Macro Index Data API
  slug: macroindex-org-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-data-api-openapi.yml
- filename: macroindex-org-health-api-openapi.yml
  format: yaml
  label: Macro Index Health API
  slug: macroindex-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-health-api-openapi.yml
- filename: macroindex-org-releases-api-openapi.yml
  format: yaml
  label: Macro Index Releases API
  slug: macroindex-org-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-releases-api-openapi.yml
- filename: macroindex-org-upcoming-api-openapi.yml
  format: yaml
  label: Macro Index Upcoming API
  slug: macroindex-org-upcoming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-upcoming-api-openapi.yml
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
  domain: macroindex.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 14:51:16 2027 GMT
  host: macroindex.org
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Macro Index Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Macro Index, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Macro Index
provider_slug: macroindex-org
slug: macroindex-org-domain-security
source_filename: macroindex-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: macroindex.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:51:16 2027 GMT\n  hsts: false\ndomains:\n- domain: macroindex.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/macroindex-org/security/macroindex-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Central Bank
- Data
- Open Source
---
