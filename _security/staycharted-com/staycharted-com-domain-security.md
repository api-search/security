---
api_specs:
- filename: staycharted-com-customers-api-openapi.yml
  format: yaml
  label: StayCharted Customers API
  slug: staycharted-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-customers-api-openapi.yml
- filename: staycharted-com-models-api-openapi.yml
  format: yaml
  label: StayCharted Models API
  slug: staycharted-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-models-api-openapi.yml
- filename: staycharted-com-partner-api-openapi.yml
  format: yaml
  label: StayCharted Partner API
  slug: staycharted-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-partner-api-openapi.yml
- filename: staycharted-com-predictions-api-openapi.yml
  format: yaml
  label: StayCharted Predictions API
  slug: staycharted-com-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-predictions-api-openapi.yml
- filename: staycharted-com-review-queue-api-openapi.yml
  format: yaml
  label: StayCharted Review Queue API
  slug: staycharted-com-review-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-review-queue-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: staycharted.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 15:19:29 2027 GMT
  host: staycharted.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: amt.staycharted.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StayCharted Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StayCharted, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: StayCharted
provider_slug: staycharted-com
slug: staycharted-com-domain-security
source_filename: staycharted-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: staycharted.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:19:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: amt.staycharted.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: staycharted.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/staycharted-com/security/staycharted-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Privacy
- Machine Learning
- Image Processing
- Document Classification
---
