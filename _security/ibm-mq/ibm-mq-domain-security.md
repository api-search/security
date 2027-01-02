---
api_specs:
- filename: ibm-mq-messaging-asyncapi.yml
  format: yaml
  label: IBM MQ JMS API
  slug: ibm-mq-jms-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/ibm-mq/asyncapi/ibm-mq-messaging-asyncapi.yml
- filename: ibm-mq-channels-api-openapi.yml
  format: yaml
  label: IBM MQ Channels API
  slug: ibm-mq-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-channels-api-openapi.yml
- filename: ibm-mq-installations-api-openapi.yml
  format: yaml
  label: IBM MQ Installations API
  slug: ibm-mq-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-installations-api-openapi.yml
- filename: ibm-mq-login-api-openapi.yml
  format: yaml
  label: IBM MQ Login API
  slug: ibm-mq-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-login-api-openapi.yml
- filename: ibm-mq-queue-managers-api-openapi.yml
  format: yaml
  label: IBM MQ Queue Managers API
  slug: ibm-mq-queue-managers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-queue-managers-api-openapi.yml
- filename: ibm-mq-queue-messaging-api-openapi.yml
  format: yaml
  label: IBM MQ Queue Messaging API
  slug: ibm-mq-queue-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-queue-messaging-api-openapi.yml
- filename: ibm-mq-queues-api-openapi.yml
  format: yaml
  label: IBM MQ Queues API
  slug: ibm-mq-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-queues-api-openapi.yml
- filename: ibm-mq-subscriptions-api-openapi.yml
  format: yaml
  label: IBM MQ Subscriptions API
  slug: ibm-mq-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-subscriptions-api-openapi.yml
- filename: ibm-mq-topic-messaging-api-openapi.yml
  format: yaml
  label: IBM MQ Topic Messaging API
  slug: ibm-mq-topic-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-topic-messaging-api-openapi.yml
- filename: ibm-mq-topics-api-openapi.yml
  format: yaml
  label: IBM MQ Topics API
  slug: ibm-mq-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibm-mq/openapi/ibm-mq-topics-api-openapi.yml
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
  domain: ibm.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - github
  - google
  - microsoft
hosts:
- cert_expires: Jun 27 23:59:59 2027 GMT
  host: www.ibm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IBM MQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IBM MQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IBM MQ
provider_slug: ibm-mq
slug: ibm-mq-domain-security
source_filename: ibm-mq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ibm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ibm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - github\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ibm-mq/security/ibm-mq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Async
- Enterprise
- Integration
- Messaging
- Middleware
- Queues
- Real-Time
---
