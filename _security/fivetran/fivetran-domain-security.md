---
api_specs:
- filename: fivetran-connections-api-openapi.yml
  format: yaml
  label: Fivetran Connections API
  slug: fivetran-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivetran/openapi/fivetran-connections-api-openapi.yml
- filename: fivetran-destinations-api-openapi.yml
  format: yaml
  label: Fivetran Destinations API
  slug: fivetran-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivetran/openapi/fivetran-destinations-api-openapi.yml
- filename: fivetran-groups-api-openapi.yml
  format: yaml
  label: Fivetran Groups API
  slug: fivetran-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivetran/openapi/fivetran-groups-api-openapi.yml
- filename: fivetran-metadata-api-openapi.yml
  format: yaml
  label: Fivetran Metadata API
  slug: fivetran-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivetran/openapi/fivetran-metadata-api-openapi.yml
- filename: fivetran-roles-api-openapi.yml
  format: yaml
  label: Fivetran Roles API
  slug: fivetran-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivetran/openapi/fivetran-roles-api-openapi.yml
- filename: fivetran-teams-api-openapi.yml
  format: yaml
  label: Fivetran Teams API
  slug: fivetran-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivetran/openapi/fivetran-teams-api-openapi.yml
- filename: fivetran-users-api-openapi.yml
  format: yaml
  label: Fivetran Users API
  slug: fivetran-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivetran/openapi/fivetran-users-api-openapi.yml
- filename: fivetran-webhooks-api-openapi.yml
  format: yaml
  label: Fivetran Webhooks API
  slug: fivetran-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivetran/openapi/fivetran-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fivetran.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Feb 15 00:24:40 2027 GMT
  host: www.fivetran.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 08:00:48 2027 GMT
  host: fivetran.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 16:13:10 2027 GMT
  host: api.fivetran.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fivetran Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fivetran, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fivetran
provider_slug: fivetran
slug: fivetran-domain-security
source_filename: fivetran-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fivetran.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:24:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fivetran.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 08:00:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fivetran.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:13:10 2027 GMT\n  hsts: null\ndomains:\n- domain: fivetran.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fivetran/security/fivetran-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Connectors
- Data Integration
- Data Pipeline
- ETL
- Software-as-a-Service
- Unified API
---
