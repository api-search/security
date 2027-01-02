---
api_specs:
- filename: railway-app-asyncapi.yml
  format: yaml
  label: Railway Logs API
  slug: railway-app-logs-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/railway-app/asyncapi/railway-app-asyncapi.yml
- filename: railway-app-oauth-api-openapi.yml
  format: yaml
  label: Railway OAuth API
  slug: railway-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/railway-app/openapi/railway-app-oauth-api-openapi.yml
- filename: railway-app-graph-ql-api-openapi.yml
  format: yaml
  label: Railway Graph QL API
  slug: railway-app-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/railway-app/openapi/railway-app-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: railway.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - stripe
hosts:
- cert_expires: Mar 13 07:30:14 2027 GMT
  host: railway.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 15:12:49 2027 GMT
  host: docs.railway.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 03:03:43 2027 GMT
  host: backboard.railway.com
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
name: Railway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Railway, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Railway
provider_slug: railway-app
slug: railway-app-domain-security
source_filename: railway-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: railway.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:30:14 2027 GMT\n  hsts: false\n- host: docs.railway.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:12:49 2027 GMT\n  hsts: false\n- host: backboard.railway.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:03:43 2027 GMT\n  hsts: false\ndomains:\n- domain: railway.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/railway-app/security/railway-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Deployment
- Platform-as-a-Service
- Cloud
- Infrastructure
- GraphQL
- DevOps
- Real-Time
---
