---
api_specs:
- filename: ai-squared-catalogs-api-openapi.yml
  format: yaml
  label: AI Squared Catalogs API
  slug: ai-squared-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-squared/openapi/ai-squared-catalogs-api-openapi.yml
- filename: ai-squared-connector-definitions-api-openapi.yml
  format: yaml
  label: AI Squared Connector Definitions API
  slug: ai-squared-connector-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-squared/openapi/ai-squared-connector-definitions-api-openapi.yml
- filename: ai-squared-connectors-api-openapi.yml
  format: yaml
  label: AI Squared Connectors API
  slug: ai-squared-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-squared/openapi/ai-squared-connectors-api-openapi.yml
- filename: ai-squared-models-api-openapi.yml
  format: yaml
  label: AI Squared Models API
  slug: ai-squared-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-squared/openapi/ai-squared-models-api-openapi.yml
- filename: ai-squared-syncrecords-api-openapi.yml
  format: yaml
  label: AI Squared Sync Records API
  slug: ai-squared-syncrecords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-squared/openapi/ai-squared-syncrecords-api-openapi.yml
- filename: ai-squared-syncrun-api-openapi.yml
  format: yaml
  label: AI Squared Sync Run API
  slug: ai-squared-syncrun-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-squared/openapi/ai-squared-syncrun-api-openapi.yml
- filename: ai-squared-syncruns-api-openapi.yml
  format: yaml
  label: AI Squared Sync Runs API
  slug: ai-squared-syncruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-squared/openapi/ai-squared-syncruns-api-openapi.yml
- filename: ai-squared-syncs-api-openapi.yml
  format: yaml
  label: AI Squared Syncs API
  slug: ai-squared-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-squared/openapi/ai-squared-syncs-api-openapi.yml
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
  domain: aisquared.ai
  mta_sts: false
  mx: 1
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
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: squared.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Mar 12 15:29:16 2027 GMT
  host: aisquared.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 16:32:17 2027 GMT
  host: docs.squared.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 11:28:28 2027 GMT
  host: api.squared.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AI Squared Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Squared, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AI Squared
provider_slug: ai-squared
slug: ai-squared-domain-security
source_filename: ai-squared-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aisquared.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 15:29:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.squared.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 16:32:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.squared.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 11:28:28 2027 GMT\n  hsts: false\ndomains:\n- domain: aisquared.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: squared.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-squared/security/ai-squared-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Integration
- Reverse ETL
- Artificial Intelligence
- Machine Learning
- Customer Data Platform
- Data Activation
- Workflow Automation
- Open Source
- MCP
- Enterprise
- A2A
---
