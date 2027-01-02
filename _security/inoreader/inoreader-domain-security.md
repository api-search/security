---
api_specs:
- filename: inoreader-accounts-api-openapi.yml
  format: yaml
  label: Inoreader Accounts API
  slug: inoreader-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inoreader/openapi/inoreader-accounts-api-openapi.yml
- filename: inoreader-oauth2-api-openapi.yml
  format: yaml
  label: Inoreader Oauth2 API
  slug: inoreader-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inoreader/openapi/inoreader-oauth2-api-openapi.yml
- filename: inoreader-reader-api-openapi.yml
  format: yaml
  label: Inoreader Reader API
  slug: inoreader-reader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inoreader/openapi/inoreader-reader-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: inoreader.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 11:05:20 2027 GMT
  host: inoreader.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 11:05:20 2027 GMT
  host: www.inoreader.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Inoreader Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inoreader, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Inoreader
provider_slug: inoreader
slug: inoreader-domain-security
source_filename: inoreader-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inoreader.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:05:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.inoreader.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:05:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: inoreader.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inoreader/security/inoreader-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- RSS
- Content Aggregation
- Productivity
---
