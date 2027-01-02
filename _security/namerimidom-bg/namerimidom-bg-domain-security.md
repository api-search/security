---
api_specs:
- filename: namerimidom-bg-search-api-openapi.yml
  format: yaml
  label: Намери Ми Дом Search API
  slug: namerimidom-bg-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namerimidom-bg/openapi/namerimidom-bg-search-api-openapi.yml
- filename: namerimidom-bg-searches-api-openapi.yml
  format: yaml
  label: Намери Ми Дом Searches API
  slug: namerimidom-bg-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namerimidom-bg/openapi/namerimidom-bg-searches-api-openapi.yml
- filename: namerimidom-bg-users-api-openapi.yml
  format: yaml
  label: Намери Ми Дом Users API
  slug: namerimidom-bg-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namerimidom-bg/openapi/namerimidom-bg-users-api-openapi.yml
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
  domain: namerimidom.bg
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 10:22:09 2027 GMT
  host: namerimidom.bg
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
name: Намери Ми Дом Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Намери Ми Дом, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Намери Ми Дом
provider_slug: namerimidom-bg
slug: namerimidom-bg-domain-security
source_filename: namerimidom-bg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: namerimidom.bg\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 10:22:09 2027 GMT\n  hsts: false\ndomains:\n- domain: namerimidom.bg\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/namerimidom-bg/security/namerimidom-bg-domain-security.yml
summary_line: TLSv1.3
tags:
- Real Estate
- Artificial Intelligence
- Property Search
- Bulgaria
- Marketplace
---
