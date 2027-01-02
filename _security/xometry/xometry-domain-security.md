---
api_specs:
- filename: xometry-jobs-api-openapi.yml
  format: yaml
  label: Xometry API
  slug: xometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-jobs-api-openapi.yml
- filename: xometry-job-media-api-openapi.yml
  format: yaml
  label: Xometry Job Media API
  slug: xometry-job-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-job-media-api-openapi.yml
- filename: xometry-line-items-api-openapi.yml
  format: yaml
  label: Xometry Line Items API
  slug: xometry-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-line-items-api-openapi.yml
- filename: xometry-offer-media-api-openapi.yml
  format: yaml
  label: Xometry Offer Media API
  slug: xometry-offer-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-offer-media-api-openapi.yml
- filename: xometry-offers-api-openapi.yml
  format: yaml
  label: Xometry Offers API
  slug: xometry-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-offers-api-openapi.yml
- filename: xometry-webhook-events-api-openapi.yml
  format: yaml
  label: Xometry Webhook Events API
  slug: xometry-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-webhook-events-api-openapi.yml
- filename: xometry-webhooks-api-openapi.yml
  format: yaml
  label: Xometry Webhooks API
  slug: xometry-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xometry/openapi/xometry-webhooks-api-openapi.yml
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
  domain: xometry.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - stripe
hosts:
- cert_expires: Jul  2 00:51:23 2027 GMT
  host: xometry.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xometry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xometry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Xometry
provider_slug: xometry
slug: xometry-domain-security
source_filename: xometry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xometry.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 00:51:23 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: xometry.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xometry/security/xometry-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Manufacturing
- CNC Machining
- 3D Printing
- Injection Molding
- Supply Chain
- Digital Marketplace
- Prototyping
- Production Parts
---
