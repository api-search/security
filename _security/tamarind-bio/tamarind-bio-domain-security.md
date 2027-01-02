---
api_specs:
- filename: tamarind-bio-agent-api-openapi.yml
  format: yaml
  label: Tamarind Bio Agent API
  slug: tamarind-bio-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-agent-api-openapi.yml
- filename: tamarind-bio-assays-api-openapi.yml
  format: yaml
  label: Tamarind Bio Assays API
  slug: tamarind-bio-assays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-assays-api-openapi.yml
- filename: tamarind-bio-custom-tools-api-openapi.yml
  format: yaml
  label: Tamarind Bio Custom Tools API
  slug: tamarind-bio-custom-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-custom-tools-api-openapi.yml
- filename: tamarind-bio-files-api-openapi.yml
  format: yaml
  label: Tamarind Bio Files API
  slug: tamarind-bio-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-files-api-openapi.yml
- filename: tamarind-bio-jobs-api-openapi.yml
  format: yaml
  label: Tamarind Bio Jobs API
  slug: tamarind-bio-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-jobs-api-openapi.yml
- filename: tamarind-bio-jobs-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Jobs Public API
  slug: tamarind-bio-jobs-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-jobs-public-api-openapi.yml
- filename: tamarind-bio-models-api-openapi.yml
  format: yaml
  label: Tamarind Bio Models API
  slug: tamarind-bio-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-models-api-openapi.yml
- filename: tamarind-bio-molecules-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Molecules Public API
  slug: tamarind-bio-molecules-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-molecules-public-api-openapi.yml
- filename: tamarind-bio-pipelines-api-openapi.yml
  format: yaml
  label: Tamarind Bio Pipelines API
  slug: tamarind-bio-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-pipelines-api-openapi.yml
- filename: tamarind-bio-pipelines-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Pipelines Public API
  slug: tamarind-bio-pipelines-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-pipelines-public-api-openapi.yml
- filename: tamarind-bio-projects-api-openapi.yml
  format: yaml
  label: Tamarind Bio Projects API
  slug: tamarind-bio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-projects-api-openapi.yml
- filename: tamarind-bio-results-api-openapi.yml
  format: yaml
  label: Tamarind Bio Results API
  slug: tamarind-bio-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-results-api-openapi.yml
- filename: tamarind-bio-service-accounts-api-openapi.yml
  format: yaml
  label: Tamarind Bio Service accounts API
  slug: tamarind-bio-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-service-accounts-api-openapi.yml
- filename: tamarind-bio-tools-api-openapi.yml
  format: yaml
  label: Tamarind Bio Tools API
  slug: tamarind-bio-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-tools-api-openapi.yml
- filename: tamarind-bio-usage-api-openapi.yml
  format: yaml
  label: Tamarind Bio Usage API
  slug: tamarind-bio-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tamarind.bio
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 01:46:36 2027 GMT
  host: www.tamarind.bio
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tamarind Bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tamarind Bio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tamarind Bio
provider_slug: tamarind-bio
slug: tamarind-bio-domain-security
source_filename: tamarind-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tamarind.bio\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:46:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tamarind.bio\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tamarind-bio/security/tamarind-bio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Computational Biology
- Protein Design
- Structure Prediction
- Drug Discovery
- Bioinformatics
- Machine Learning
- MCP
---
