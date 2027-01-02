---
api_specs:
- filename: cloudflare-queues-consumer-api-openapi.yml
  format: yaml
  label: Cloudflare Queues Consumer API
  slug: cloudflare-queues-consumer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-queues/openapi/cloudflare-queues-consumer-api-openapi.yml
- filename: cloudflare-queues-messages-api-openapi.yml
  format: yaml
  label: Cloudflare Queues Messages API
  slug: cloudflare-queues-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-queues/openapi/cloudflare-queues-messages-api-openapi.yml
- filename: cloudflare-queues-metrics-api-openapi.yml
  format: yaml
  label: Cloudflare Queues Metrics API
  slug: cloudflare-queues-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-queues/openapi/cloudflare-queues-metrics-api-openapi.yml
- filename: cloudflare-queues-queue-api-openapi.yml
  format: yaml
  label: Cloudflare Queues Queue API
  slug: cloudflare-queues-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-queues/openapi/cloudflare-queues-queue-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cloudflare.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Feb 13 10:17:38 2027 GMT
  host: www.cloudflare.com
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
- cert_expires: Feb  8 20:58:33 2027 GMT
  host: developers.cloudflare.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar 10 01:01:19 2027 GMT
  host: api.cloudflare.com
  hsts: true
  hsts_max_age: 15552000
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
name: Cloudflare Queues Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudflare Queues, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cloudflare Queues
provider_slug: cloudflare-queues
slug: cloudflare-queues-domain-security
source_filename: cloudflare-queues-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudflare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:17:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.cloudflare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:58:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.cloudflare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:01:19 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: cloudflare.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n \
  \ - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudflare-queues/security/cloudflare-queues-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Messaging
- Message Queue
- Serverless
- Workers
- Cloudflare
- Async
- Dead Letter Queue
- Event-Driven
---
