---
api_specs:
- filename: sparkpost-dkim-keys-api-openapi.yml
  format: yaml
  label: SparkPost DKIM Keys API
  slug: sparkpost-dkim-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-dkim-keys-api-openapi.yml
- filename: sparkpost-events-api-openapi.yml
  format: yaml
  label: SparkPost Events API
  slug: sparkpost-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-events-api-openapi.yml
- filename: sparkpost-inbound-domains-api-openapi.yml
  format: yaml
  label: SparkPost Inbound Domains API
  slug: sparkpost-inbound-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-inbound-domains-api-openapi.yml
- filename: sparkpost-metrics-api-openapi.yml
  format: yaml
  label: SparkPost Metrics API
  slug: sparkpost-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-metrics-api-openapi.yml
- filename: sparkpost-recipient-lists-api-openapi.yml
  format: yaml
  label: SparkPost Recipient Lists API
  slug: sparkpost-recipient-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-recipient-lists-api-openapi.yml
- filename: sparkpost-relay-webhooks-api-openapi.yml
  format: yaml
  label: SparkPost Relay Webhooks API
  slug: sparkpost-relay-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-relay-webhooks-api-openapi.yml
- filename: sparkpost-sending-domains-api-openapi.yml
  format: yaml
  label: SparkPost Sending Domains API
  slug: sparkpost-sending-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-sending-domains-api-openapi.yml
- filename: sparkpost-subaccounts-api-openapi.yml
  format: yaml
  label: SparkPost Subaccounts API
  slug: sparkpost-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-subaccounts-api-openapi.yml
- filename: sparkpost-suppression-list-api-openapi.yml
  format: yaml
  label: SparkPost Suppression List API
  slug: sparkpost-suppression-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-suppression-list-api-openapi.yml
- filename: sparkpost-templates-api-openapi.yml
  format: yaml
  label: SparkPost Templates API
  slug: sparkpost-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-templates-api-openapi.yml
- filename: sparkpost-transmissions-api-openapi.yml
  format: yaml
  label: SparkPost Transmissions API
  slug: sparkpost-transmissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-transmissions-api-openapi.yml
- filename: sparkpost-webhooks-api-openapi.yml
  format: yaml
  label: SparkPost Webhooks API
  slug: sparkpost-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparkpost/openapi/sparkpost-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sparkpost.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
hosts:
- cert_expires: May 10 23:59:59 2027 GMT
  host: www.sparkpost.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 22:03:53 2027 GMT
  host: developers.sparkpost.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: api.sparkpost.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SparkPost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SparkPost, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SparkPost
provider_slug: sparkpost
slug: sparkpost-domain-security
source_filename: sparkpost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sparkpost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.sparkpost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 22:03:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sparkpost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sparkpost.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sparkpost/security/sparkpost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Transactional Email
- Marketing Email
- Email Delivery
- SMTP
- Webhook
- Analytics
- Templates
- Suppression
---
