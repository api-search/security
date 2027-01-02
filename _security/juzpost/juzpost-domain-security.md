---
api_specs:
- filename: juzpost-accounts-api-openapi.yml
  format: yaml
  label: JuzPost Accounts API
  slug: juzpost-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juzpost/openapi/juzpost-accounts-api-openapi.yml
- filename: juzpost-identity-api-openapi.yml
  format: yaml
  label: JuzPost Identity API
  slug: juzpost-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juzpost/openapi/juzpost-identity-api-openapi.yml
- filename: juzpost-posts-api-openapi.yml
  format: yaml
  label: JuzPost Posts API
  slug: juzpost-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juzpost/openapi/juzpost-posts-api-openapi.yml
- filename: juzpost-scheduling-api-openapi.yml
  format: yaml
  label: JuzPost Scheduling API
  slug: juzpost-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juzpost/openapi/juzpost-scheduling-api-openapi.yml
- filename: juzpost-storage-api-openapi.yml
  format: yaml
  label: JuzPost Storage API
  slug: juzpost-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juzpost/openapi/juzpost-storage-api-openapi.yml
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
  domain: juzpost.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Mar  4 04:30:12 2027 GMT
  host: www.juzpost.com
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
- cert_expires: Mar  4 04:30:12 2027 GMT
  host: api.juzpost.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: JuzPost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JuzPost, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: JuzPost
provider_slug: juzpost
slug: juzpost-domain-security
source_filename: juzpost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.juzpost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 04:30:12 2027 GMT\n  hsts: false\n- host: api.juzpost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 04:30:12 2027 GMT\n  hsts: false\ndomains:\n- domain: juzpost.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/juzpost/security/juzpost-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social Media
- Scheduling
- Automation
- Artificial Intelligence
- Marketing
---
