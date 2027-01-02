---
api_specs:
- filename: amazon-eventbridge-archives-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Archives API
  slug: amazon-eventbridge-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-archives-api-openapi.yml
- filename: amazon-eventbridge-event-buses-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Event Buses API
  slug: amazon-eventbridge-event-buses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-event-buses-api-openapi.yml
- filename: amazon-eventbridge-events-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Events API
  slug: amazon-eventbridge-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-events-api-openapi.yml
- filename: amazon-eventbridge-rules-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Rules API
  slug: amazon-eventbridge-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-rules-api-openapi.yml
- filename: amazon-eventbridge-targets-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Targets API
  slug: amazon-eventbridge-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-targets-api-openapi.yml
- filename: amazon-eventbridge-api-destination-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Eventbridge Api Destination API
  slug: amazon-eventbridge-api-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-api-destination-api-openapi.yml
- filename: amazon-eventbridge-connection-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Eventbridge Connection API
  slug: amazon-eventbridge-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-connection-api-openapi.yml
- filename: amazon-eventbridge-endpoint-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Eventbridge Endpoint API
  slug: amazon-eventbridge-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-endpoint-api-openapi.yml
- filename: amazon-eventbridge-event-bus-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Eventbridge Event Bus API
  slug: amazon-eventbridge-event-bus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-event-bus-api-openapi.yml
- filename: amazon-eventbridge-operations-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Eventbridge Operations API
  slug: amazon-eventbridge-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-operations-api-openapi.yml
- filename: amazon-eventbridge-partner-event-source-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Eventbridge Partner Event Source API
  slug: amazon-eventbridge-partner-event-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-partner-event-source-api-openapi.yml
- filename: amazon-eventbridge-replay-api-openapi.yml
  format: yaml
  label: Amazon EventBridge Eventbridge Replay API
  slug: amazon-eventbridge-replay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eventbridge/openapi/amazon-eventbridge-replay-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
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
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: events.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon EventBridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon EventBridge, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon EventBridge
provider_slug: amazon-eventbridge
slug: amazon-eventbridge-domain-security
source_filename: amazon-eventbridge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: events.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n \
  \ - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-eventbridge/security/amazon-eventbridge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Event Bus
- Event-Driven
- Event
- Integration
- Serverless
---
