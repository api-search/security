---
api_specs:
- filename: dbnomics-search-api-openapi.yml
  format: yaml
  label: DBnomics Search API
  slug: dbnomics-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbnomics/openapi/dbnomics-search-api-openapi.yml
- filename: dbnomics-series-api-openapi.yml
  format: yaml
  label: DBnomics Series API
  slug: dbnomics-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbnomics/openapi/dbnomics-series-api-openapi.yml
- filename: dbnomics-last-updates-api-openapi.yml
  format: yaml
  label: DBnomics Last Updates API
  slug: dbnomics-last-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbnomics/openapi/dbnomics-last-updates-api-openapi.yml
- filename: dbnomics-datasets-api-openapi.yml
  format: yaml
  label: DBnomics Datasets API
  slug: dbnomics-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbnomics/openapi/dbnomics-datasets-api-openapi.yml
- filename: dbnomics-providers-api-openapi.yml
  format: yaml
  label: DBnomics Providers API
  slug: dbnomics-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbnomics/openapi/dbnomics-providers-api-openapi.yml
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
  domain: nomics.world
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 06:57:16 2027 GMT
  host: db.nomics.world
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 14:06:34 2027 GMT
  host: api.db.nomics.world
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DBnomics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DBnomics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DBnomics
provider_slug: dbnomics
slug: dbnomics-domain-security
source_filename: dbnomics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: db.nomics.world\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 06:57:16 2027 GMT\n  hsts: false\n- host: api.db.nomics.world\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:06:34 2027 GMT\n  hsts: null\ndomains:\n- domain: nomics.world\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dbnomics/security/dbnomics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Economic Indicators
- Macroeconomics
- Open Data
- Statistics
- Time Series
- Government Data
---
