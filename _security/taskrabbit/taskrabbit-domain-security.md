---
api_specs:
- filename: taskrabbit-delivery-api-openapi.yml
  format: yaml
  label: TaskRabbit Delivery API
  slug: taskrabbit-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskrabbit/openapi/taskrabbit-delivery-api-openapi.yml
- filename: taskrabbit-home-services-availability-api-openapi.yml
  format: yaml
  label: TaskRabbit Home Services Availability API
  slug: taskrabbit-home-services-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskrabbit/openapi/taskrabbit-home-services-availability-api-openapi.yml
- filename: taskrabbit-home-services-booking-api-openapi.yml
  format: yaml
  label: TaskRabbit Home Services Booking API
  slug: taskrabbit-home-services-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskrabbit/openapi/taskrabbit-home-services-booking-api-openapi.yml
- filename: taskrabbit-home-services-catalog-api-openapi.yml
  format: yaml
  label: TaskRabbit Home Services Catalog API
  slug: taskrabbit-home-services-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskrabbit/openapi/taskrabbit-home-services-catalog-api-openapi.yml
- filename: taskrabbit-home-services-estimate-api-openapi.yml
  format: yaml
  label: TaskRabbit Home Services Estimate API
  slug: taskrabbit-home-services-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskrabbit/openapi/taskrabbit-home-services-estimate-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: taskrabbit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - openai
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dolly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - miro
hosts:
- cert_expires: Jun 24 01:26:03 2027 GMT
  host: www.taskrabbit.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 04:25:38 2027 GMT
  host: developer.taskrabbit.com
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
- cert_expires: Jan 27 03:53:42 2027 GMT
  host: papi.dolly.com
  hsts: null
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
name: TaskRabbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TaskRabbit, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TaskRabbit
provider_slug: taskrabbit
slug: taskrabbit-domain-security
source_filename: taskrabbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.taskrabbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 01:26:03 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developer.taskrabbit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:25:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: papi.dolly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 03:53:42 2027 GMT\n  hsts: null\ndomains:\n- domain: taskrabbit.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dolly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskrabbit/security/taskrabbit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gig Economy
- Handyman
- Home Services
- Marketplace
- Delivery
- Moving
- Partner API
- IKEA
---
