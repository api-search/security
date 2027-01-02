---
api_specs:
- filename: plexe-auth-api-openapi.yml
  format: yaml
  label: Plexe Auth API
  slug: plexe-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-auth-api-openapi.yml
- filename: plexe-autosuggest-api-openapi.yml
  format: yaml
  label: Plexe Autosuggest API
  slug: plexe-autosuggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-autosuggest-api-openapi.yml
- filename: plexe-batches-api-openapi.yml
  format: yaml
  label: Plexe Batches API
  slug: plexe-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-batches-api-openapi.yml
- filename: plexe-catalogue-search-api-openapi.yml
  format: yaml
  label: Plexe Catalogue search API
  slug: plexe-catalogue-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-catalogue-search-api-openapi.yml
- filename: plexe-data-api-openapi.yml
  format: yaml
  label: Plexe Data API
  slug: plexe-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-data-api-openapi.yml
- filename: plexe-database-api-openapi.yml
  format: yaml
  label: Plexe Database API
  slug: plexe-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-database-api-openapi.yml
- filename: plexe-feedback-api-openapi.yml
  format: yaml
  label: Plexe Feedback API
  slug: plexe-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-feedback-api-openapi.yml
- filename: plexe-health-api-openapi.yml
  format: yaml
  label: Plexe Health API
  slug: plexe-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-health-api-openapi.yml
- filename: plexe-hotel-mapping-api-openapi.yml
  format: yaml
  label: Plexe Hotel mapping API
  slug: plexe-hotel-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-hotel-mapping-api-openapi.yml
- filename: plexe-models-api-openapi.yml
  format: yaml
  label: Plexe Models API
  slug: plexe-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-models-api-openapi.yml
- filename: plexe-plexerestapi-api-openapi.yml
  format: yaml
  label: Plexe Plexe Rest API
  slug: plexe-plexerestapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-plexerestapi-api-openapi.yml
- filename: plexe-room-mapping-api-openapi.yml
  format: yaml
  label: Plexe Room mapping API
  slug: plexe-room-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-room-mapping-api-openapi.yml
- filename: plexe-system-api-openapi.yml
  format: yaml
  label: Plexe System API
  slug: plexe-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-system-api-openapi.yml
- filename: plexe-uploads-api-openapi.yml
  format: yaml
  label: Plexe Uploads API
  slug: plexe-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-uploads-api-openapi.yml
- filename: plexe-usage-api-openapi.yml
  format: yaml
  label: Plexe Usage API
  slug: plexe-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-usage-api-openapi.yml
- filename: plexe-vision-api-openapi.yml
  format: yaml
  label: Plexe Vision API
  slug: plexe-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plexe/openapi/plexe-vision-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plexe.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 13:48:40 2027 GMT
  host: plexe.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plexe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plexe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Plexe
provider_slug: plexe
slug: plexe-domain-security
source_filename: plexe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plexe.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 13:48:40 2027 GMT\n  hsts: false\ndomains:\n- domain: plexe.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plexe/security/plexe-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- AI Agents
- Travel
- Hotels
- Room Mapping
---
