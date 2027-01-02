---
api_specs:
- filename: fairvalid-com-balance-api-openapi.yml
  format: yaml
  label: FairValid Balance API
  slug: fairvalid-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairvalid-com/openapi/fairvalid-com-balance-api-openapi.yml
- filename: fairvalid-com-fairmatch-api-openapi.yml
  format: yaml
  label: FairValid Fair Match API
  slug: fairvalid-com-fairmatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairvalid-com/openapi/fairvalid-com-fairmatch-api-openapi.yml
- filename: fairvalid-com-jobs-api-openapi.yml
  format: yaml
  label: FairValid Jobs API
  slug: fairvalid-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairvalid-com/openapi/fairvalid-com-jobs-api-openapi.yml
- filename: fairvalid-com-simulator-api-openapi.yml
  format: yaml
  label: FairValid Simulator API
  slug: fairvalid-com-simulator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairvalid-com/openapi/fairvalid-com-simulator-api-openapi.yml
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
  domain: fairvalid.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 23:12:57 2027 GMT
  host: fairvalid.com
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
name: FairValid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FairValid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FairValid
provider_slug: fairvalid-com
slug: fairvalid-com-domain-security
source_filename: fairvalid-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fairvalid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:12:57 2027 GMT\n  hsts: false\ndomains:\n- domain: fairvalid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fairvalid-com/security/fairvalid-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Email Verification
- Contact Search
- Sales
- Marketing
---
