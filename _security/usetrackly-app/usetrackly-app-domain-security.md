---
api_specs:
- filename: usetrackly-app-companies-api-openapi.yml
  format: yaml
  label: Trackly Companies API
  slug: usetrackly-app-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usetrackly-app/openapi/usetrackly-app-companies-api-openapi.yml
- filename: usetrackly-app-jobs-api-openapi.yml
  format: yaml
  label: Trackly Jobs API
  slug: usetrackly-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usetrackly-app/openapi/usetrackly-app-jobs-api-openapi.yml
- filename: usetrackly-app-user-api-openapi.yml
  format: yaml
  label: Trackly User API
  slug: usetrackly-app-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usetrackly-app/openapi/usetrackly-app-user-api-openapi.yml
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
  domain: usetrackly.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: closeai.mba
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 03:28:59 2027 GMT
  host: usetrackly.app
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
- cert_expires: Jan 24 17:56:24 2027 GMT
  host: closeai.mba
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Trackly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trackly, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trackly
provider_slug: usetrackly-app
slug: usetrackly-app-domain-security
source_filename: usetrackly-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usetrackly.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 03:28:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: closeai.mba\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:56:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usetrackly.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: closeai.mba\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usetrackly-app/security/usetrackly-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job Search
- Student Recruiting
- AI Agents
- Career Page Monitoring
---
