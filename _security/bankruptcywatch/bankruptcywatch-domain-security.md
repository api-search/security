---
api_specs:
- filename: bankruptcywatch-cases-api-openapi.yml
  format: yaml
  label: BankruptcyWatch Cases API
  slug: bankruptcywatch-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankruptcywatch/openapi/bankruptcywatch-cases-api-openapi.yml
- filename: bankruptcywatch-claims-api-openapi.yml
  format: yaml
  label: BankruptcyWatch Claims API
  slug: bankruptcywatch-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankruptcywatch/openapi/bankruptcywatch-claims-api-openapi.yml
- filename: bankruptcywatch-docket-api-openapi.yml
  format: yaml
  label: BankruptcyWatch Docket API
  slug: bankruptcywatch-docket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankruptcywatch/openapi/bankruptcywatch-docket-api-openapi.yml
- filename: bankruptcywatch-monitoring-api-openapi.yml
  format: yaml
  label: BankruptcyWatch Monitoring API
  slug: bankruptcywatch-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankruptcywatch/openapi/bankruptcywatch-monitoring-api-openapi.yml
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
  domain: bankruptcywatch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 10:42:55 2027 GMT
  host: www.bankruptcywatch.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.bankruptcywatch.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BankruptcyWatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BankruptcyWatch, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BankruptcyWatch
provider_slug: bankruptcywatch
slug: bankruptcywatch-domain-security
source_filename: bankruptcywatch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bankruptcywatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:42:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bankruptcywatch.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bankruptcywatch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bankruptcywatch/security/bankruptcywatch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bankruptcy
- Compliance
- Court Data
- Legal
- Lending
- PACER
---
