---
api_specs:
- filename: amazon-sns-amazon-sns-amazon-simple-notification-service-sns-api-api-openapi.yml
  format: yaml
  label: Amazon SNS Amazon SNS Amazon Simple Notification Service (SNS) API
  slug: amazon-sns-amazon-sns-amazon-simple-notification-service-sns-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-amazon-sns-amazon-simple-notification-service-sns-api-api-openapi.yml
- filename: amazon-sns-platform-applications-api-openapi.yml
  format: yaml
  label: Amazon SNS Platform Applications API
  slug: amazon-sns-platform-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-platform-applications-api-openapi.yml
- filename: amazon-sns-publishing-api-openapi.yml
  format: yaml
  label: Amazon SNS Publishing API
  slug: amazon-sns-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-publishing-api-openapi.yml
- filename: amazon-sns-sms-api-openapi.yml
  format: yaml
  label: Amazon SNS SMS API
  slug: amazon-sns-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-sms-api-openapi.yml
- filename: amazon-sns-subscriptions-api-openapi.yml
  format: yaml
  label: Amazon SNS Subscriptions API
  slug: amazon-sns-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-subscriptions-api-openapi.yml
- filename: amazon-sns-topics-api-openapi.yml
  format: yaml
  label: Amazon SNS Topics API
  slug: amazon-sns-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-topics-api-openapi.yml
- filename: amazon-sns-operations-api-openapi.yml
  format: yaml
  label: Amazon SNS Sns Operations API
  slug: amazon-sns-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-operations-api-openapi.yml
- filename: amazon-sns-sms-sandbox-phone-number-api-openapi.yml
  format: yaml
  label: Amazon SNS Sns Sms Sandbox Phone Number API
  slug: amazon-sns-sms-sandbox-phone-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-sns/openapi/amazon-sns-sms-sandbox-phone-number-api-openapi.yml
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Amazon SNS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon SNS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon SNS
provider_slug: amazon-sns
slug: amazon-sns-domain-security
source_filename: amazon-sns-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-sns/security/amazon-sns-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Email
- Messaging
- Notification
- Pub/Sub
- Push Notifications
- SMS
---
