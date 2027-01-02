---
api_specs:
- filename: argilla-authentication-api-openapi.yml
  format: yaml
  label: Argilla Authentication API
  slug: argilla-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-authentication-api-openapi.yml
- filename: argilla-datasets-api-openapi.yml
  format: yaml
  label: Argilla Datasets API
  slug: argilla-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-datasets-api-openapi.yml
- filename: argilla-fields-api-openapi.yml
  format: yaml
  label: Argilla Fields API
  slug: argilla-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-fields-api-openapi.yml
- filename: argilla-info-api-openapi.yml
  format: yaml
  label: Argilla Info API
  slug: argilla-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-info-api-openapi.yml
- filename: argilla-jobs-api-openapi.yml
  format: yaml
  label: Argilla Jobs API
  slug: argilla-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-jobs-api-openapi.yml
- filename: argilla-metadata-properties-api-openapi.yml
  format: yaml
  label: Argilla metadata properties API
  slug: argilla-metadata-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-metadata-properties-api-openapi.yml
- filename: argilla-questions-api-openapi.yml
  format: yaml
  label: Argilla Questions API
  slug: argilla-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-questions-api-openapi.yml
- filename: argilla-records-api-openapi.yml
  format: yaml
  label: Argilla Records API
  slug: argilla-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-records-api-openapi.yml
- filename: argilla-responses-api-openapi.yml
  format: yaml
  label: Argilla Responses API
  slug: argilla-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-responses-api-openapi.yml
- filename: argilla-settings-api-openapi.yml
  format: yaml
  label: Argilla Settings API
  slug: argilla-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-settings-api-openapi.yml
- filename: argilla-suggestions-api-openapi.yml
  format: yaml
  label: Argilla Suggestions API
  slug: argilla-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-suggestions-api-openapi.yml
- filename: argilla-users-api-openapi.yml
  format: yaml
  label: Argilla Users API
  slug: argilla-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-users-api-openapi.yml
- filename: argilla-vectors-settings-api-openapi.yml
  format: yaml
  label: Argilla Vectors Settings API
  slug: argilla-vectors-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-vectors-settings-api-openapi.yml
- filename: argilla-webhooks-api-openapi.yml
  format: yaml
  label: Argilla Webhooks API
  slug: argilla-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-webhooks-api-openapi.yml
- filename: argilla-workspaces-api-openapi.yml
  format: yaml
  label: Argilla Workspaces API
  slug: argilla-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argilla/openapi/argilla-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: argilla.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 14:53:47 2027 GMT
  host: argilla.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 15:36:47 2027 GMT
  host: docs.argilla.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Argilla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Argilla, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Argilla
provider_slug: argilla
slug: argilla-domain-security
source_filename: argilla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: argilla.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:53:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.argilla.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 15:36:47 2027 GMT\n  hsts: false\ndomains:\n- domain: argilla.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/argilla/security/argilla-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Annotation
- LLM
- Natural Language Processing
- RLHF
- Machine Learning
- Datasets
- Open Source
- Human Feedback
- Fine-Tuning
- Hugging Face
---
