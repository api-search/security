---
api_specs:
- filename: bis-item-queries-api-openapi.yml
  format: yaml
  label: BIS Item queries API
  slug: bis-item-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bis/openapi/bis-item-queries-api-openapi.yml
- filename: bis-structure-queries-api-openapi.yml
  format: yaml
  label: BIS Structure queries API
  slug: bis-structure-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bis/openapi/bis-structure-queries-api-openapi.yml
- filename: bis-data-availability-queries-api-openapi.yml
  format: yaml
  label: BIS Data availability queries API
  slug: bis-data-availability-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bis/openapi/bis-data-availability-queries-api-openapi.yml
- filename: bis-data-queries-api-openapi.yml
  format: yaml
  label: BIS Data queries API
  slug: bis-data-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bis/openapi/bis-data-queries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "quovadisglobal.com"
  - 0 issue "digicert.com"
  - 0 issue "swisssign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bis.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - cisco
  - google
  - webex
hosts:
- cert_expires: Jan 18 01:03:29 2027 GMT
  host: www.bis.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 02:06:28 2027 GMT
  host: stats.bis.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BIS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BIS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BIS
provider_slug: bis
slug: bis-domain-security
source_filename: bis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bis.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 01:03:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stats.bis.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:06:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bis.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"quovadisglobal.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"swisssign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - cisco\n  - google\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bis/security/bis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Statistics
- Banking Data
- Derivatives
- Exchange Rates
- Central Bank
- SDMX
- Open Data
- International Finance
---
