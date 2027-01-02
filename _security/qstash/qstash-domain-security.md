---
api_specs:
- filename: qstash-dead-letter-queue-api-openapi.yml
  format: yaml
  label: QStash Dead Letter Queue API
  slug: qstash-dead-letter-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qstash/openapi/qstash-dead-letter-queue-api-openapi.yml
- filename: qstash-flow-control-api-openapi.yml
  format: yaml
  label: QStash Flow Control API
  slug: qstash-flow-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qstash/openapi/qstash-flow-control-api-openapi.yml
- filename: qstash-logs-api-openapi.yml
  format: yaml
  label: QStash Logs API
  slug: qstash-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qstash/openapi/qstash-logs-api-openapi.yml
- filename: qstash-messages-api-openapi.yml
  format: yaml
  label: QStash Messages API
  slug: qstash-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qstash/openapi/qstash-messages-api-openapi.yml
- filename: qstash-queues-api-openapi.yml
  format: yaml
  label: QStash Queues API
  slug: qstash-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qstash/openapi/qstash-queues-api-openapi.yml
- filename: qstash-schedules-api-openapi.yml
  format: yaml
  label: QStash Schedules API
  slug: qstash-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qstash/openapi/qstash-schedules-api-openapi.yml
- filename: qstash-url-groups-api-openapi.yml
  format: yaml
  label: QStash URL Groups API
  slug: qstash-url-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qstash/openapi/qstash-url-groups-api-openapi.yml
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
  domain: upstash.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upstash.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 17:09:03 2027 GMT
  host: upstash.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 23:59:59 2027 GMT
  host: qstash.upstash.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: QStash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QStash, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: QStash
provider_slug: qstash
slug: qstash-domain-security
source_filename: qstash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upstash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:09:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: qstash.upstash.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: upstash.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: upstash.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue\
  \ \"amazonaws.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qstash/security/qstash-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Message Queue
- Task Scheduling
- Serverless
- HTTP Messaging
- Background Jobs
- Webhook
- Dead Letter Queue
- Cron
- Upstash
---
