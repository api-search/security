---
api_specs:
- filename: quandl-databases-api-openapi.yml
  format: yaml
  label: Quandl (Nasdaq Data Link) Databases API
  slug: quandl-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandl/openapi/quandl-databases-api-openapi.yml
- filename: quandl-datasets-api-openapi.yml
  format: yaml
  label: Quandl (Nasdaq Data Link) Datasets API
  slug: quandl-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandl/openapi/quandl-datasets-api-openapi.yml
- filename: quandl-tables-api-openapi.yml
  format: yaml
  label: Quandl (Nasdaq Data Link) Tables API
  slug: quandl-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandl/openapi/quandl-tables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nasdaq.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - globalsign
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb  9 04:44:16 2027 GMT
  host: data.nasdaq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 22:39:21 2027 GMT
  host: docs.data.nasdaq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quandl (Nasdaq Data Link) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quandl (Nasdaq Data Link), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quandl (Nasdaq Data Link)
provider_slug: quandl
slug: quandl-domain-security
source_filename: quandl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: data.nasdaq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:44:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.data.nasdaq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:39:21 2027 GMT\n  hsts: null\ndomains:\n- domain: nasdaq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quandl/security/quandl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Market Data
- Economic Data
- Time Series
- Streaming
---
