---
api_specs:
- filename: octoparse-action-api-openapi.yml
  format: yaml
  label: Octoparse Action API
  slug: octoparse-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-action-api-openapi.yml
- filename: octoparse-actions-api-openapi.yml
  format: yaml
  label: Octoparse Actions API
  slug: octoparse-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-actions-api-openapi.yml
- filename: octoparse-cloud-extraction-api-openapi.yml
  format: yaml
  label: Octoparse Cloud_ Extraction API
  slug: octoparse-cloud-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-cloud-extraction-api-openapi.yml
- filename: octoparse-copy-api-openapi.yml
  format: yaml
  label: Octoparse Copy API
  slug: octoparse-copy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-copy-api-openapi.yml
- filename: octoparse-data-api-openapi.yml
  format: yaml
  label: Octoparse Data API
  slug: octoparse-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-data-api-openapi.yml
- filename: octoparse-files-api-openapi.yml
  format: yaml
  label: Octoparse Files API
  slug: octoparse-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-files-api-openapi.yml
- filename: octoparse-group-api-openapi.yml
  format: yaml
  label: Octoparse Group API
  slug: octoparse-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-group-api-openapi.yml
- filename: octoparse-groups-api-openapi.yml
  format: yaml
  label: Octoparse Groups API
  slug: octoparse-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-groups-api-openapi.yml
- filename: octoparse-items-api-openapi.yml
  format: yaml
  label: Octoparse Items API
  slug: octoparse-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-items-api-openapi.yml
- filename: octoparse-search-api-openapi.yml
  format: yaml
  label: Octoparse Search API
  slug: octoparse-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-search-api-openapi.yml
- filename: octoparse-statuses-api-openapi.yml
  format: yaml
  label: Octoparse Statuses API
  slug: octoparse-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-statuses-api-openapi.yml
- filename: octoparse-stop-api-openapi.yml
  format: yaml
  label: Octoparse Stop API
  slug: octoparse-stop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-stop-api-openapi.yml
- filename: octoparse-subtasks-api-openapi.yml
  format: yaml
  label: Octoparse Subtasks API
  slug: octoparse-subtasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-subtasks-api-openapi.yml
- filename: octoparse-token-api-openapi.yml
  format: yaml
  label: Octoparse Token API
  slug: octoparse-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octoparse/openapi/octoparse-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: octoparse.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 10 23:59:59 2027 GMT
  host: www.octoparse.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 15:46:48 2027 GMT
  host: openapi.octoparse.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Octoparse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octoparse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Octoparse
provider_slug: octoparse
slug: octoparse-domain-security
source_filename: octoparse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.octoparse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 23:59:59 2027 GMT\n  hsts: false\n- host: openapi.octoparse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:46:48 2027 GMT\n  hsts: null\ndomains:\n- domain: octoparse.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octoparse/security/octoparse-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Harvesting
- Web Scraping
---
