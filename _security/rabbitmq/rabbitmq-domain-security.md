---
api_specs:
- filename: rabbitmq-messaging.yml
  format: yaml
  label: RabbitMQ AMQP Messaging API
  slug: rabbitmq-amqp-messaging-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/rabbitmq/asyncapi/rabbitmq-messaging.yml
- filename: rabbitmq-bindings-api-openapi.yml
  format: yaml
  label: RabbitMQ Bindings API
  slug: rabbitmq-bindings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-bindings-api-openapi.yml
- filename: rabbitmq-channels-api-openapi.yml
  format: yaml
  label: RabbitMQ Channels API
  slug: rabbitmq-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-channels-api-openapi.yml
- filename: rabbitmq-connections-api-openapi.yml
  format: yaml
  label: RabbitMQ Connections API
  slug: rabbitmq-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-connections-api-openapi.yml
- filename: rabbitmq-definitions-api-openapi.yml
  format: yaml
  label: RabbitMQ Definitions API
  slug: rabbitmq-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-definitions-api-openapi.yml
- filename: rabbitmq-exchanges-api-openapi.yml
  format: yaml
  label: RabbitMQ Exchanges API
  slug: rabbitmq-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-exchanges-api-openapi.yml
- filename: rabbitmq-health-api-openapi.yml
  format: yaml
  label: RabbitMQ Health API
  slug: rabbitmq-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-health-api-openapi.yml
- filename: rabbitmq-nodes-api-openapi.yml
  format: yaml
  label: RabbitMQ Nodes API
  slug: rabbitmq-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-nodes-api-openapi.yml
- filename: rabbitmq-overview-api-openapi.yml
  format: yaml
  label: RabbitMQ Overview API
  slug: rabbitmq-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-overview-api-openapi.yml
- filename: rabbitmq-permissions-api-openapi.yml
  format: yaml
  label: RabbitMQ Permissions API
  slug: rabbitmq-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-permissions-api-openapi.yml
- filename: rabbitmq-policies-api-openapi.yml
  format: yaml
  label: RabbitMQ Policies API
  slug: rabbitmq-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-policies-api-openapi.yml
- filename: rabbitmq-queues-api-openapi.yml
  format: yaml
  label: RabbitMQ Queues API
  slug: rabbitmq-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-queues-api-openapi.yml
- filename: rabbitmq-users-api-openapi.yml
  format: yaml
  label: RabbitMQ Users API
  slug: rabbitmq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-users-api-openapi.yml
- filename: rabbitmq-virtual-hosts-api-openapi.yml
  format: yaml
  label: RabbitMQ Virtual Hosts API
  slug: rabbitmq-virtual-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitmq/openapi/rabbitmq-virtual-hosts-api-openapi.yml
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
  domain: rabbitmq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 21:14:36 2027 GMT
  host: www.rabbitmq.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RabbitMQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RabbitMQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RabbitMQ
provider_slug: rabbitmq
slug: rabbitmq-domain-security
source_filename: rabbitmq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rabbitmq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:14:36 2027 GMT\n  hsts: false\ndomains:\n- domain: rabbitmq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rabbitmq/security/rabbitmq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Queues
- RabbitMQ
- AMQP
- Distributed Systems
- Event Streaming
- Message Broker
- Messaging
- Real-Time
---
