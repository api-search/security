---
api_specs:
- filename: madkudu-accounts-api-openapi.yml
  format: yaml
  label: MadKudu Accounts API
  slug: madkudu-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-accounts-api-openapi.yml
- filename: madkudu-ai-api-openapi.yml
  format: yaml
  label: MadKudu AI API
  slug: madkudu-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-ai-api-openapi.yml
- filename: madkudu-companies-api-openapi.yml
  format: yaml
  label: MadKudu Companies API
  slug: madkudu-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-companies-api-openapi.yml
- filename: madkudu-enrichment-api-openapi.yml
  format: yaml
  label: MadKudu Enrichment API
  slug: madkudu-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-enrichment-api-openapi.yml
- filename: madkudu-ingestion-api-openapi.yml
  format: yaml
  label: MadKudu Ingestion API
  slug: madkudu-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-ingestion-api-openapi.yml
- filename: madkudu-job-changes-api-openapi.yml
  format: yaml
  label: MadKudu Job Changes API
  slug: madkudu-job-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-job-changes-api-openapi.yml
- filename: madkudu-lookup-api-openapi.yml
  format: yaml
  label: MadKudu Lookup API
  slug: madkudu-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-lookup-api-openapi.yml
- filename: madkudu-organisation-api-openapi.yml
  format: yaml
  label: MadKudu Organisation API
  slug: madkudu-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-organisation-api-openapi.yml
- filename: madkudu-persons-api-openapi.yml
  format: yaml
  label: MadKudu Persons API
  slug: madkudu-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-persons-api-openapi.yml
- filename: madkudu-search-api-openapi.yml
  format: yaml
  label: MadKudu Search API
  slug: madkudu-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-search-api-openapi.yml
- filename: madkudu-sourcing-api-openapi.yml
  format: yaml
  label: MadKudu Sourcing API
  slug: madkudu-sourcing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-sourcing-api-openapi.yml
- filename: madkudu-utilities-api-openapi.yml
  format: yaml
  label: MadKudu Utilities API
  slug: madkudu-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madkudu/openapi/madkudu-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:maxime.gaudin@madkudu.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: madkudu.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: madkudu.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 03:36:56 2027 GMT
  host: developers.madkudu.com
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
- cert_expires: May  4 23:59:59 2027 GMT
  host: madapi.madkudu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MadKudu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MadKudu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MadKudu
provider_slug: madkudu
slug: madkudu-domain-security
source_filename: madkudu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: madkudu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: false\n- host: developers.madkudu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:36:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: madapi.madkudu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: madkudu.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:maxime.gaudin@madkudu.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/madkudu/security/madkudu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Applicative Saas
- Sales Intelligence
- Lead Scoring
- Predictive Analytics
- Account Intelligence
- Data Enrichment
- MCP
- Agents
- Go-To-Market
---
