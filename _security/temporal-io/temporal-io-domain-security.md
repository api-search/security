---
api_specs:
- filename: temporal-io-cluster-api-openapi.yml
  format: yaml
  label: Temporal Cluster API
  slug: temporal-io-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temporal-io/openapi/temporal-io-cluster-api-openapi.yml
- filename: temporal-io-namespaces-api-openapi.yml
  format: yaml
  label: Temporal Namespaces API
  slug: temporal-io-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temporal-io/openapi/temporal-io-namespaces-api-openapi.yml
- filename: temporal-io-workflow-lifecycle-api-openapi.yml
  format: yaml
  label: Temporal Workflow Lifecycle API
  slug: temporal-io-workflow-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temporal-io/openapi/temporal-io-workflow-lifecycle-api-openapi.yml
- filename: temporal-io-workflow-messaging-api-openapi.yml
  format: yaml
  label: Temporal Workflow Messaging API
  slug: temporal-io-workflow-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temporal-io/openapi/temporal-io-workflow-messaging-api-openapi.yml
- filename: temporal-io-workflows-api-openapi.yml
  format: yaml
  label: Temporal Workflows API
  slug: temporal-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temporal-io/openapi/temporal-io-workflows-api-openapi.yml
- filename: temporal-io-operatorservice-api-openapi.yml
  format: yaml
  label: Temporal Operator Service API
  slug: temporal-io-operatorservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temporal-io/openapi/temporal-io-operatorservice-api-openapi.yml
- filename: temporal-io-workflowservice-api-openapi.yml
  format: yaml
  label: Temporal Workflow Service API
  slug: temporal-io-workflowservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temporal-io/openapi/temporal-io-workflowservice-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: temporal.io
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: tmprl.cloud
  spf: true
hosts:
- cert_expires: Jan 23 08:22:20 2027 GMT
  host: temporal.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 19:47:22 2027 GMT
  host: docs.temporal.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:32:47 2027 GMT
  host: saas-api.tmprl.cloud
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Temporal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Temporal, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Temporal
provider_slug: temporal-io
slug: temporal-io-domain-security
source_filename: temporal-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: temporal.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 08:22:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.temporal.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:47:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: saas-api.tmprl.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:32:47 2027 GMT\n  hsts: null\ndomains:\n- domain: temporal.io\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: tmprl.cloud\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/temporal-io/security/temporal-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Durable Execution
- Workflow Orchestration
- gRPC
- Workflows
- Open Source
- Temporal Cloud
- Workflow Automation
---
