---
api_specs:
- filename: predicthq-events-api-openapi.yml
  format: yaml
  label: PredictHQ Events API
  slug: predicthq-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predicthq/openapi/predicthq-events-api-openapi.yml
- filename: predicthq-features-api-openapi.yml
  format: yaml
  label: PredictHQ Features API
  slug: predicthq-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predicthq/openapi/predicthq-features-api-openapi.yml
- filename: predicthq-places-api-openapi.yml
  format: yaml
  label: PredictHQ Places API
  slug: predicthq-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predicthq/openapi/predicthq-places-api-openapi.yml
- filename: predicthq-suggested-radius-api-openapi.yml
  format: yaml
  label: PredictHQ Suggested Radius API
  slug: predicthq-suggested-radius-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predicthq/openapi/predicthq-suggested-radius-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: predicthq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
  - slack
hosts:
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: www.predicthq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api.predicthq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PredictHQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PredictHQ, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PredictHQ
provider_slug: predicthq
slug: predicthq-domain-security
source_filename: predicthq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.predicthq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.predicthq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: predicthq.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/predicthq/security/predicthq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Demand Intelligence
- Event
- Forecasting
- Machine Learning
- Real-World Events
---
