---
api_specs:
- filename: finic-ask-api-openapi.yml
  format: yaml
  label: Finic Ask API
  slug: finic-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-ask-api-openapi.yml
- filename: finic-business-records-api-openapi.yml
  format: yaml
  label: Finic Business records API
  slug: finic-business-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-business-records-api-openapi.yml
- filename: finic-businesses-api-openapi.yml
  format: yaml
  label: Finic Businesses API
  slug: finic-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-businesses-api-openapi.yml
- filename: finic-calibrate-api-openapi.yml
  format: yaml
  label: Finic Calibrate API
  slug: finic-calibrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-calibrate-api-openapi.yml
- filename: finic-events-api-openapi.yml
  format: yaml
  label: Finic Events API
  slug: finic-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-events-api-openapi.yml
- filename: finic-identify-api-openapi.yml
  format: yaml
  label: Finic Identify API
  slug: finic-identify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-identify-api-openapi.yml
- filename: finic-jobs-api-openapi.yml
  format: yaml
  label: Finic Jobs API
  slug: finic-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-jobs-api-openapi.yml
- filename: finic-score-api-openapi.yml
  format: yaml
  label: Finic Score API
  slug: finic-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-score-api-openapi.yml
- filename: finic-screenings-api-openapi.yml
  format: yaml
  label: Finic Screenings API
  slug: finic-screenings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-screenings-api-openapi.yml
- filename: finic-verifications-api-openapi.yml
  format: yaml
  label: Finic Verifications API
  slug: finic-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-verifications-api-openapi.yml
- filename: finic-webhooks-api-openapi.yml
  format: yaml
  label: Finic Webhooks API
  slug: finic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finic/openapi/finic-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: finic.ai
  spf: true
hosts:
- cert_expires: Feb 27 18:20:21 2027 GMT
  host: www.finic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Finic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Finic
provider_slug: finic
slug: finic-domain-security
source_filename: finic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.finic.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 18:20:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: finic.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finic/security/finic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Fraud Prevention
- Real-Time
- Decisioning
---
