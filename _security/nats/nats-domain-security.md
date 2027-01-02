---
api_specs:
- filename: nats-messaging-asyncapi.yml
  format: yaml
  label: NATS Messaging API
  slug: nats-messaging-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/nats/properties/nats-messaging-asyncapi.yml
- filename: nats-jetstream-api-asyncapi.yml
  format: yaml
  label: NATS JetStream Management API
  slug: nats-jetstream-management-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/nats/properties/nats-jetstream-api-asyncapi.yml
- filename: nats-accounts-api-openapi.yml
  format: yaml
  label: NATS Accounts API
  slug: nats-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-accounts-api-openapi.yml
- filename: nats-connections-api-openapi.yml
  format: yaml
  label: NATS Connections API
  slug: nats-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-connections-api-openapi.yml
- filename: nats-gateways-api-openapi.yml
  format: yaml
  label: NATS Gateways API
  slug: nats-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-gateways-api-openapi.yml
- filename: nats-health-api-openapi.yml
  format: yaml
  label: NATS Health API
  slug: nats-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-health-api-openapi.yml
- filename: nats-jetstream-api-openapi.yml
  format: yaml
  label: NATS JetStream API
  slug: nats-jetstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-jetstream-api-openapi.yml
- filename: nats-leaf-nodes-api-openapi.yml
  format: yaml
  label: NATS Leaf Nodes API
  slug: nats-leaf-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-leaf-nodes-api-openapi.yml
- filename: nats-routes-api-openapi.yml
  format: yaml
  label: NATS Routes API
  slug: nats-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-routes-api-openapi.yml
- filename: nats-server-api-openapi.yml
  format: yaml
  label: NATS Server API
  slug: nats-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-server-api-openapi.yml
- filename: nats-subscriptions-api-openapi.yml
  format: yaml
  label: NATS Subscriptions API
  slug: nats-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nats/openapi/nats-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nats.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 22:07:05 2027 GMT
  host: nats.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 09:38:32 2027 GMT
  host: docs.nats.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NATS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NATS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NATS
provider_slug: nats
slug: nats-domain-security
source_filename: nats-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nats.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:07:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nats.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 09:38:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nats.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nats/security/nats-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- NATS
- Cloud-Native
- IoT
- Message Broker
- Microservices
- Pub/Sub
- Real-Time
---
