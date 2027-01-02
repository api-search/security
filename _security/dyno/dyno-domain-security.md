---
api_specs:
- filename: dyno-admin-api-openapi.yml
  format: yaml
  label: Dyno Admin API
  slug: dyno-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-admin-api-openapi.yml
- filename: dyno-agents-api-openapi.yml
  format: yaml
  label: Dyno Agents API
  slug: dyno-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-agents-api-openapi.yml
- filename: dyno-artifacts-api-openapi.yml
  format: yaml
  label: Dyno Artifacts API
  slug: dyno-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-artifacts-api-openapi.yml
- filename: dyno-assets-api-openapi.yml
  format: yaml
  label: Dyno Assets API
  slug: dyno-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-assets-api-openapi.yml
- filename: dyno-auth-api-openapi.yml
  format: yaml
  label: Dyno Auth API
  slug: dyno-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-auth-api-openapi.yml
- filename: dyno-datasets-api-openapi.yml
  format: yaml
  label: Dyno Datasets API
  slug: dyno-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-datasets-api-openapi.yml
- filename: dyno-files-api-openapi.yml
  format: yaml
  label: Dyno Files API
  slug: dyno-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-files-api-openapi.yml
- filename: dyno-health-api-openapi.yml
  format: yaml
  label: Dyno Health API
  slug: dyno-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-health-api-openapi.yml
- filename: dyno-ingest-api-openapi.yml
  format: yaml
  label: Dyno Ingest API
  slug: dyno-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-ingest-api-openapi.yml
- filename: dyno-jobs-api-openapi.yml
  format: yaml
  label: Dyno Jobs API
  slug: dyno-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-jobs-api-openapi.yml
- filename: dyno-phi-api-openapi.yml
  format: yaml
  label: Dyno Phi API
  slug: dyno-phi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-phi-api-openapi.yml
- filename: dyno-protocols-api-openapi.yml
  format: yaml
  label: Dyno Protocols API
  slug: dyno-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-protocols-api-openapi.yml
- filename: dyno-research-notes-api-openapi.yml
  format: yaml
  label: Dyno Research Notes API
  slug: dyno-research-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-research-notes-api-openapi.yml
- filename: dyno-runs-api-openapi.yml
  format: yaml
  label: Dyno Runs API
  slug: dyno-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-runs-api-openapi.yml
- filename: dyno-tools-api-openapi.yml
  format: yaml
  label: Dyno Tools API
  slug: dyno-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-tools-api-openapi.yml
- filename: dyno-tutorial-api-openapi.yml
  format: yaml
  label: Dyno Tutorial API
  slug: dyno-tutorial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-tutorial-api-openapi.yml
- filename: dyno-workflows-api-openapi.yml
  format: yaml
  label: Dyno Workflows API
  slug: dyno-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno/openapi/dyno-workflows-api-openapi.yml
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
  domain: dynotx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - notion
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dyno-agents.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 03:16:41 2027 GMT
  host: www.dynotx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 22:47:45 2027 GMT
  host: design.dynotx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 19:52:51 2027 GMT
  host: api.dyno-agents.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dyno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dyno, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dyno
provider_slug: dyno
slug: dyno-domain-security
source_filename: dyno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dynotx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:16:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: design.dynotx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:47:45 2027 GMT\n  hsts: null\n- host: api.dyno-agents.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:52:51 2027 GMT\n  hsts: null\ndomains:\n- domain: dynotx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - notion\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dyno-agents.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dyno/security/dyno-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biotechnology
- Gene Therapy
- Genetic Medicine
- Gene Delivery
- AAV Capsid
- Artificial Intelligence
- Machine Learning
- Drug Discovery
- Healthcare
- Protein Design
- Protein Structure Prediction
- Bioinformatics
- Computational Biology
- AI Agents
- Life Sciences
---
