---
api_specs:
- filename: netapi-com-free-datasets-api-openapi.yml
  format: yaml
  label: NetAPI Telecom Free Datasets API
  slug: netapi-com-free-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapi-com/openapi/netapi-com-free-datasets-api-openapi.yml
- filename: netapi-com-json-api-api-openapi.yml
  format: yaml
  label: NetAPI Telecom JSON API
  slug: netapi-com-json-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapi-com/openapi/netapi-com-json-api-api-openapi.yml
- filename: netapi-com-reference-api-openapi.yml
  format: yaml
  label: NetAPI Telecom Reference API
  slug: netapi-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapi-com/openapi/netapi-com-reference-api-openapi.yml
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
  domain: netapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 16:12:50 2027 GMT
  host: netapi.com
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
name: NetAPI Telecom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NetAPI Telecom, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NetAPI Telecom
provider_slug: netapi-com
slug: netapi-com-domain-security
source_filename: netapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:12:50 2027 GMT\n  hsts: false\ndomains:\n- domain: netapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netapi-com/security/netapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Domain Lists
- DNS Data
- WHOIS
- Threat Intelligence
- Data Feed
---
