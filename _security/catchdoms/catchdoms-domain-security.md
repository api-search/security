---
api_specs:
- filename: catchdoms-domains-api-openapi.yml
  format: yaml
  label: CatchDoms Expired Domains API Domains API
  slug: catchdoms-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catchdoms/openapi/catchdoms-domains-api-openapi.yml
- filename: catchdoms-free-api-openapi.yml
  format: yaml
  label: CatchDoms Expired Domains API Free API
  slug: catchdoms-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catchdoms/openapi/catchdoms-free-api-openapi.yml
- filename: catchdoms-pending-delete-api-openapi.yml
  format: yaml
  label: CatchDoms Expired Domains API Pending Delete API
  slug: catchdoms-pending-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catchdoms/openapi/catchdoms-pending-delete-api-openapi.yml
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
  domain: catchdoms.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  4 19:17:43 2027 GMT
  host: catchdoms.com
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
name: CatchDoms Expired Domains API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CatchDoms Expired Domains API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CatchDoms Expired Domains API
provider_slug: catchdoms
slug: catchdoms-domain-security
source_filename: catchdoms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: catchdoms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 19:17:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: catchdoms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/catchdoms/security/catchdoms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Domains
- SEO
- Expired
---
