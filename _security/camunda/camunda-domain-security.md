---
api_specs:
- filename: camunda-cluster-api-openapi.yml
  format: yaml
  label: Camunda Cluster API
  slug: camunda-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-cluster-api-openapi.yml
- filename: camunda-decisions-api-openapi.yml
  format: yaml
  label: Camunda Decisions API
  slug: camunda-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-decisions-api-openapi.yml
- filename: camunda-deployments-api-openapi.yml
  format: yaml
  label: Camunda Deployments API
  slug: camunda-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-deployments-api-openapi.yml
- filename: camunda-incidents-api-openapi.yml
  format: yaml
  label: Camunda Incidents API
  slug: camunda-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-incidents-api-openapi.yml
- filename: camunda-jobs-api-openapi.yml
  format: yaml
  label: Camunda Jobs API
  slug: camunda-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-jobs-api-openapi.yml
- filename: camunda-messages-api-openapi.yml
  format: yaml
  label: Camunda Messages API
  slug: camunda-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-messages-api-openapi.yml
- filename: camunda-process-definitions-api-openapi.yml
  format: yaml
  label: Camunda Process Definitions API
  slug: camunda-process-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-process-definitions-api-openapi.yml
- filename: camunda-process-instances-api-openapi.yml
  format: yaml
  label: Camunda Process Instances API
  slug: camunda-process-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-process-instances-api-openapi.yml
- filename: camunda-signals-api-openapi.yml
  format: yaml
  label: Camunda Signals API
  slug: camunda-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-signals-api-openapi.yml
- filename: camunda-user-tasks-api-openapi.yml
  format: yaml
  label: Camunda User Tasks API
  slug: camunda-user-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camunda/openapi/camunda-user-tasks-api-openapi.yml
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
  domain: camunda.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - notion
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
  domain: camunda.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 20:30:07 2027 GMT
  host: camunda.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: docs.camunda.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Camunda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Camunda, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Camunda
provider_slug: camunda
slug: camunda-domain-security
source_filename: camunda-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: camunda.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 20:30:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.camunda.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: camunda.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: camunda.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/camunda/security/camunda-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- BPMN
- Business Process Management
- Process Automation
- Workflows
- Workflow Automation
---
