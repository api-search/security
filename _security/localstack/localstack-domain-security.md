---
api_specs:
- filename: localstack-aws-api-openapi.yml
  format: yaml
  label: LocalStack Aws API
  slug: localstack-aws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localstack/openapi/localstack-aws-api-openapi.yml
- filename: localstack-localstack-api-openapi.yml
  format: yaml
  label: LocalStack API
  slug: localstack-localstack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localstack/openapi/localstack-localstack-api-openapi.yml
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
  domain: localstack.cloud
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 02:32:42 2027 GMT
  host: www.localstack.cloud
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
- cert_expires: Jan 17 13:31:55 2027 GMT
  host: docs.localstack.cloud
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
- host: localhost.localstack.cloud
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LocalStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LocalStack, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LocalStack
provider_slug: localstack
slug: localstack-domain-security
source_filename: localstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.localstack.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:32:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.localstack.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 13:31:55 2027 GMT\n  hsts: false\n- host: localhost.localstack.cloud\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: localstack.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/localstack/security/localstack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- Cloud
- Amazon Web Services
- Emulator
- Testing
- DevOps
- Serverless
- Infrastructure
---
