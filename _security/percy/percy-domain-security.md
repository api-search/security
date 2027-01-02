---
api_specs:
- filename: percy-builds-api-openapi.yml
  format: yaml
  label: Percy Builds API
  slug: percy-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percy/openapi/percy-builds-api-openapi.yml
- filename: percy-projects-api-openapi.yml
  format: yaml
  label: Percy Projects API
  slug: percy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percy/openapi/percy-projects-api-openapi.yml
- filename: percy-snapshots-api-openapi.yml
  format: yaml
  label: Percy Snapshots API
  slug: percy-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percy/openapi/percy-snapshots-api-openapi.yml
- filename: percy-visual-git-api-openapi.yml
  format: yaml
  label: Percy Visual Git API
  slug: percy-visual-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percy/openapi/percy-visual-git-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: percy.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: browserstack.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Jan 24 21:04:25 2027 GMT
  host: percy.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan  4 23:01:55 2027 GMT
  host: www.browserstack.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Percy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Percy, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Percy
provider_slug: percy
slug: percy-domain-security
source_filename: percy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: percy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:04:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.browserstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:01:55 2027 GMT\n  hsts: null\ndomains:\n- domain: percy.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n- domain: browserstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/percy/security/percy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Visual Testing
- Visual Regression
- Screenshots
- QA
- Testing
- CI/CD
- BrowserStack
- Developer Tools
---
