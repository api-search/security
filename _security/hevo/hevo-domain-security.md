---
api_specs:
- filename: hevo-destinations-api-openapi.yml
  format: yaml
  label: Hevo Destinations API
  slug: hevo-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-destinations-api-openapi.yml
- filename: hevo-event-types-api-openapi.yml
  format: yaml
  label: Hevo Event Types API
  slug: hevo-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-event-types-api-openapi.yml
- filename: hevo-metadata-api-openapi.yml
  format: yaml
  label: Hevo Metadata API
  slug: hevo-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-metadata-api-openapi.yml
- filename: hevo-models-api-openapi.yml
  format: yaml
  label: Hevo Models API
  slug: hevo-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-models-api-openapi.yml
- filename: hevo-oauth-accounts-api-openapi.yml
  format: yaml
  label: Hevo OAuth Accounts API
  slug: hevo-oauth-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-oauth-accounts-api-openapi.yml
- filename: hevo-objects-api-openapi.yml
  format: yaml
  label: Hevo Objects API
  slug: hevo-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-objects-api-openapi.yml
- filename: hevo-pipeline-jobs-api-openapi.yml
  format: yaml
  label: Hevo Pipeline Jobs API
  slug: hevo-pipeline-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-pipeline-jobs-api-openapi.yml
- filename: hevo-pipeline-objects-api-openapi.yml
  format: yaml
  label: Hevo Pipeline Objects API
  slug: hevo-pipeline-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-pipeline-objects-api-openapi.yml
- filename: hevo-pipelines-api-openapi.yml
  format: yaml
  label: Hevo Pipelines API
  slug: hevo-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-pipelines-api-openapi.yml
- filename: hevo-schema-mappings-api-openapi.yml
  format: yaml
  label: Hevo Schema Mappings API
  slug: hevo-schema-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-schema-mappings-api-openapi.yml
- filename: hevo-transformations-api-openapi.yml
  format: yaml
  label: Hevo Transformations API
  slug: hevo-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-transformations-api-openapi.yml
- filename: hevo-users-api-openapi.yml
  format: yaml
  label: Hevo Users API
  slug: hevo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-users-api-openapi.yml
- filename: hevo-workflows-api-openapi.yml
  format: yaml
  label: Hevo Workflows API
  slug: hevo-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hevo/openapi/hevo-workflows-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: hevodata.com
  spf: true
hosts:
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: hevodata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hevo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hevo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Hevo
provider_slug: hevo
slug: hevo-domain-security
source_filename: hevo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hevodata.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hevodata.com\n  dnssec: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hevo/security/hevo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Integration
- ETL
- Data Pipeline
- Software-as-a-Service
- Automation
---
