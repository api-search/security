---
api_specs:
- filename: monday-com-webhooks-asyncapi.yml
  format: yaml
  label: Monday.com API
  slug: monday-com
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/monday-com/refs/heads/main/asyncapi/monday-com-webhooks-asyncapi.yml
- filename: monday-com-monday-com-platform-graphql-api-api-openapi.yml
  format: yaml
  label: Monday.com Platform GraphQL API
  slug: monday-com-monday-com-platform-graphql-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monday-com/openapi/monday-com-monday-com-platform-graphql-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: monday.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - dropbox
  - google
  - miro
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Jun 17 10:11:37 2027 GMT
  host: www.monday.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 20:21:24 2027 GMT
  host: developer.monday.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 17 10:11:37 2027 GMT
  host: api.monday.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Monday.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monday.com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Monday.com
provider_slug: monday-com
slug: monday-com-domain-security
source_filename: monday-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.monday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 10:11:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.monday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:21:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.monday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 10:11:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: monday.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - dropbox\n  - google\n  - miro\n  - openai\n  - stripe\n\
  \  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monday-com/security/monday-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Work Management
- CRM
- Automation
- GraphQL
- Collaboration
- A2A
- Project Management
---
