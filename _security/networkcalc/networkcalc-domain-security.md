---
api_specs:
- filename: networkcalc-binary-converter-api-openapi.yml
  format: yaml
  label: NetworkCalc Binary Converter API
  slug: networkcalc-binary-converter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkcalc/openapi/networkcalc-binary-converter-api-openapi.yml
- filename: networkcalc-dns-api-openapi.yml
  format: yaml
  label: NetworkCalc DNS API
  slug: networkcalc-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkcalc/openapi/networkcalc-dns-api-openapi.yml
- filename: networkcalc-encoder-api-openapi.yml
  format: yaml
  label: NetworkCalc Encoder API
  slug: networkcalc-encoder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkcalc/openapi/networkcalc-encoder-api-openapi.yml
- filename: networkcalc-security-api-openapi.yml
  format: yaml
  label: NetworkCalc Security API
  slug: networkcalc-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkcalc/openapi/networkcalc-security-api-openapi.yml
- filename: networkcalc-subnet-calculator-api-openapi.yml
  format: yaml
  label: NetworkCalc Subnet Calculator API
  slug: networkcalc-subnet-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/networkcalc/openapi/networkcalc-subnet-calculator-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: networkcalc.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Mar  5 11:46:42 2027 GMT
  host: networkcalc.com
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
name: NetworkCalc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NetworkCalc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: NetworkCalc
provider_slug: networkcalc
slug: networkcalc-domain-security
source_filename: networkcalc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: networkcalc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 11:46:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: networkcalc.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/networkcalc/security/networkcalc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Networking
- DNS
- Security
- Subnetting
- Domains
- Calculator
---
