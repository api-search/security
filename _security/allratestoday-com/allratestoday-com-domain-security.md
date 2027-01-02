---
api_specs:
- filename: allratestoday-com-authentication-api-openapi.yml
  format: yaml
  label: allratestoday-com Authentication API
  slug: allratestoday-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-authentication-api-openapi.yml
- filename: allratestoday-com-central-bank-rates-api-openapi.yml
  format: yaml
  label: allratestoday-com Central Bank Rates API
  slug: allratestoday-com-central-bank-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-central-bank-rates-api-openapi.yml
- filename: allratestoday-com-compatibility-api-openapi.yml
  format: yaml
  label: allratestoday-com Compatibility API
  slug: allratestoday-com-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-compatibility-api-openapi.yml
- filename: allratestoday-com-market-rates-api-openapi.yml
  format: yaml
  label: allratestoday-com Market Rates API
  slug: allratestoday-com-market-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-market-rates-api-openapi.yml
- filename: allratestoday-com-open-endpoints-api-openapi.yml
  format: yaml
  label: allratestoday-com Open Endpoints API
  slug: allratestoday-com-open-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-open-endpoints-api-openapi.yml
- filename: allratestoday-com-reference-rate-api-openapi.yml
  format: yaml
  label: allratestoday-com Reference Rate API
  slug: allratestoday-com-reference-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-reference-rate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: allratestoday.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 15:02:13 2027 GMT
  host: allratestoday.com
  hsts: true
  hsts_max_age: 31536000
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
name: allratestoday-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for allratestoday-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: allratestoday-com
provider_slug: allratestoday-com
slug: allratestoday-com-domain-security
source_filename: allratestoday-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: allratestoday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:02:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: allratestoday.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allratestoday-com/security/allratestoday-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Exchange Rates
- Data
---
