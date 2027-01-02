---
api_specs:
- filename: metabolon-assistant-api-openapi.yml
  format: yaml
  label: Metabolon Assistant API
  slug: metabolon-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-assistant-api-openapi.yml
- filename: metabolon-auth-api-openapi.yml
  format: yaml
  label: Metabolon Auth API
  slug: metabolon-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-auth-api-openapi.yml
- filename: metabolon-decentralization-api-openapi.yml
  format: yaml
  label: Metabolon Decentralization API
  slug: metabolon-decentralization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-decentralization-api-openapi.yml
- filename: metabolon-eula-api-openapi.yml
  format: yaml
  label: Metabolon Eula API
  slug: metabolon-eula-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-eula-api-openapi.yml
- filename: metabolon-files-api-openapi.yml
  format: yaml
  label: Metabolon Files API
  slug: metabolon-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-files-api-openapi.yml
- filename: metabolon-health-api-openapi.yml
  format: yaml
  label: Metabolon Health API
  slug: metabolon-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-health-api-openapi.yml
- filename: metabolon-labvantagefiles-api-openapi.yml
  format: yaml
  label: Metabolon Lab Vantage Files API
  slug: metabolon-labvantagefiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-labvantagefiles-api-openapi.yml
- filename: metabolon-projects-api-openapi.yml
  format: yaml
  label: Metabolon Projects API
  slug: metabolon-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-projects-api-openapi.yml
- filename: metabolon-reports-api-openapi.yml
  format: yaml
  label: Metabolon Reports API
  slug: metabolon-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-reports-api-openapi.yml
- filename: metabolon-samplesets-api-openapi.yml
  format: yaml
  label: Metabolon Sample Sets API
  slug: metabolon-samplesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-samplesets-api-openapi.yml
- filename: metabolon-samplesetsinfo-api-openapi.yml
  format: yaml
  label: Metabolon Sample Sets Info API
  slug: metabolon-samplesetsinfo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-samplesetsinfo-api-openapi.yml
- filename: metabolon-search-api-openapi.yml
  format: yaml
  label: Metabolon Search API
  slug: metabolon-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-search-api-openapi.yml
- filename: metabolon-sharedfile-api-openapi.yml
  format: yaml
  label: Metabolon Shared File API
  slug: metabolon-sharedfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-sharedfile-api-openapi.yml
- filename: metabolon-spectraldata-api-openapi.yml
  format: yaml
  label: Metabolon Spectral Data API
  slug: metabolon-spectraldata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-spectraldata-api-openapi.yml
- filename: metabolon-status-api-openapi.yml
  format: yaml
  label: Metabolon Status API
  slug: metabolon-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-status-api-openapi.yml
- filename: metabolon-studybuilder-api-openapi.yml
  format: yaml
  label: Metabolon Study Builder API
  slug: metabolon-studybuilder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-studybuilder-api-openapi.yml
- filename: metabolon-users-api-openapi.yml
  format: yaml
  label: Metabolon Users API
  slug: metabolon-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-users-api-openapi.yml
- filename: metabolon-pipeline-status-api-openapi.yml
  format: yaml
  label: Metabolon Pipeline Status API
  slug: metabolon-pipeline-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabolon/openapi/metabolon-pipeline-status-api-openapi.yml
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
  domain: metabolon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - miro
  - openai
hosts:
- cert_expires: Feb 23 05:23:12 2027 GMT
  host: www.metabolon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: portal-api.prod.metabolon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Metabolon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metabolon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Metabolon
provider_slug: metabolon
slug: metabolon-domain-security
source_filename: metabolon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metabolon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:23:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal-api.prod.metabolon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: metabolon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metabolon/security/metabolon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Metabolomics
- Life Sciences
- Bioinformatics
- Multiomics
- Biotechnology
- Drug Discovery
- Precision Medicine
- Microbiome
- Biomarkers
- Contract Research
- Laboratory
---
