---
api_specs:
- filename: conductor-oss-events-api-openapi.yml
  format: yaml
  label: Conductor OSS Events API
  slug: conductor-oss-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor-oss/openapi/conductor-oss-events-api-openapi.yml
- filename: conductor-oss-metadata-api-openapi.yml
  format: yaml
  label: Conductor OSS Metadata API
  slug: conductor-oss-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor-oss/openapi/conductor-oss-metadata-api-openapi.yml
- filename: conductor-oss-tasks-api-openapi.yml
  format: yaml
  label: Conductor OSS Tasks API
  slug: conductor-oss-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor-oss/openapi/conductor-oss-tasks-api-openapi.yml
- filename: conductor-oss-workflow-api-openapi.yml
  format: yaml
  label: Conductor OSS Workflow API
  slug: conductor-oss-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor-oss/openapi/conductor-oss-workflow-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: conductor-oss.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orkes.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: conductor-oss.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 21:26:35 2027 GMT
  host: cloud.orkes.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: docs.conductor-oss.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Conductor OSS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conductor OSS, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Conductor OSS
provider_slug: conductor-oss
slug: conductor-oss-domain-security
source_filename: conductor-oss-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: conductor-oss.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: cloud.orkes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:26:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.conductor-oss.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: conductor-oss.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: orkes.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conductor-oss/security/conductor-oss-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Durable Execution
- Event-Driven
- Microservices
- Netflix
- Open Source
- Orchestration
- Workflow Engine
- Workflows
---
