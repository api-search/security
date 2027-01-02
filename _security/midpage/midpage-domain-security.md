---
api_specs:
- filename: midpage-opinions-api-openapi.yml
  format: yaml
  label: Midpage Opinions API
  slug: midpage-opinions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midpage/openapi/midpage-opinions-api-openapi.yml
- filename: midpage-search-api-openapi.yml
  format: yaml
  label: Midpage Search API
  slug: midpage-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midpage/openapi/midpage-search-api-openapi.yml
- filename: midpage-user-api-openapi.yml
  format: yaml
  label: Midpage User API
  slug: midpage-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midpage/openapi/midpage-user-api-openapi.yml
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
  domain: midpage.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apidocumentation.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 07:20:08 2027 GMT
  host: www.midpage.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 06:01:39 2027 GMT
  host: app.midpage.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 16:14:56 2027 GMT
  host: midpage-docs.apidocumentation.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Midpage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Midpage, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Midpage
provider_slug: midpage
slug: midpage-domain-security
source_filename: midpage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.midpage.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:20:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.midpage.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 06:01:39 2027 GMT\n  hsts: null\n- host: midpage-docs.apidocumentation.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:14:56 2027 GMT\n  hsts: false\ndomains:\n- domain: midpage.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apidocumentation.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/midpage/security/midpage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal
- Case Law
- Legal Research
- Search
- Artificial Intelligence
---
