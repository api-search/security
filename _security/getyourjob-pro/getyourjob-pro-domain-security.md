---
api_specs:
- filename: getyourjob-pro-api-keys-api-openapi.yml
  format: yaml
  label: GetYourJob API Keys API
  slug: getyourjob-pro-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-api-keys-api-openapi.yml
- filename: getyourjob-pro-document-parsing-api-openapi.yml
  format: yaml
  label: GetYourJob Document Parsing API
  slug: getyourjob-pro-document-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-document-parsing-api-openapi.yml
- filename: getyourjob-pro-enrichment-api-openapi.yml
  format: yaml
  label: GetYourJob Enrichment API
  slug: getyourjob-pro-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-enrichment-api-openapi.yml
- filename: getyourjob-pro-eval-api-openapi.yml
  format: yaml
  label: GetYourJob Eval API
  slug: getyourjob-pro-eval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-eval-api-openapi.yml
- filename: getyourjob-pro-health-api-openapi.yml
  format: yaml
  label: GetYourJob Health API
  slug: getyourjob-pro-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-health-api-openapi.yml
- filename: getyourjob-pro-index-api-openapi.yml
  format: yaml
  label: GetYourJob Index API
  slug: getyourjob-pro-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-index-api-openapi.yml
- filename: getyourjob-pro-matching-api-openapi.yml
  format: yaml
  label: GetYourJob Matching API
  slug: getyourjob-pro-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-matching-api-openapi.yml
- filename: getyourjob-pro-matching-session-api-openapi.yml
  format: yaml
  label: GetYourJob Matching Session API
  slug: getyourjob-pro-matching-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-matching-session-api-openapi.yml
- filename: getyourjob-pro-model-api-openapi.yml
  format: yaml
  label: GetYourJob Model API
  slug: getyourjob-pro-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-model-api-openapi.yml
- filename: getyourjob-pro-root-api-openapi.yml
  format: yaml
  label: GetYourJob Root API
  slug: getyourjob-pro-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-root-api-openapi.yml
- filename: getyourjob-pro-usage-api-openapi.yml
  format: yaml
  label: GetYourJob Usage API
  slug: getyourjob-pro-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-usage-api-openapi.yml
- filename: getyourjob-pro-users-api-openapi.yml
  format: yaml
  label: GetYourJob Users API
  slug: getyourjob-pro-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-users-api-openapi.yml
- filename: getyourjob-pro-webhooks-api-openapi.yml
  format: yaml
  label: GetYourJob Webhooks API
  slug: getyourjob-pro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-webhooks-api-openapi.yml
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
  domain: getyourjob.pro
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 04:42:20 2027 GMT
  host: getyourjob.pro
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GetYourJob Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetYourJob, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: GetYourJob
provider_slug: getyourjob-pro
slug: getyourjob-pro-domain-security
source_filename: getyourjob-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getyourjob.pro\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 04:42:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getyourjob.pro\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getyourjob-pro/security/getyourjob-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- IT
- Employment
- Recruiting
- France
- Platform
---
