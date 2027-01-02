---
api_specs:
- filename: overview
  format: yaml
  label: Census Management API
  slug: census-management-api
  spec_type: Postman
  url: https://www.postman.com/getcensus/workspace/census-api/overview
- filename: getcensus-destinations-api-openapi.yml
  format: yaml
  label: Census Destinations API
  slug: getcensus-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcensus/openapi/getcensus-destinations-api-openapi.yml
- filename: getcensus-models-api-openapi.yml
  format: yaml
  label: Census Models API
  slug: getcensus-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcensus/openapi/getcensus-models-api-openapi.yml
- filename: getcensus-segments-api-openapi.yml
  format: yaml
  label: Census Segments API
  slug: getcensus-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcensus/openapi/getcensus-segments-api-openapi.yml
- filename: getcensus-sources-api-openapi.yml
  format: yaml
  label: Census Sources API
  slug: getcensus-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcensus/openapi/getcensus-sources-api-openapi.yml
- filename: getcensus-syncruns-api-openapi.yml
  format: yaml
  label: Census Sync Runs API
  slug: getcensus-syncruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcensus/openapi/getcensus-syncruns-api-openapi.yml
- filename: getcensus-syncs-api-openapi.yml
  format: yaml
  label: Census Syncs API
  slug: getcensus-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcensus/openapi/getcensus-syncs-api-openapi.yml
- filename: getcensus-workspaces-api-openapi.yml
  format: yaml
  label: Census Workspaces API
  slug: getcensus-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcensus/openapi/getcensus-workspaces-api-openapi.yml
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
  domain: getcensus.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
  - hubspot
  - microsoft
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
- cert_expires: Feb 13 07:44:31 2027 GMT
  host: www.getcensus.com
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
- cert_expires: Mar  4 08:00:48 2027 GMT
  host: fivetran.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: app.getcensus.com
  hsts: true
  hsts_max_age: 631138519
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Census Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Census, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Census
provider_slug: getcensus
slug: getcensus-domain-security
source_filename: getcensus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getcensus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:44:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fivetran.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 08:00:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.getcensus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 631138519\ndomains:\n- domain: getcensus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fivetran.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getcensus/security/getcensus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sync
- Census
- Reverse ETL
- Data Activation
- Data Warehouse
- CRM
- Marketing Automation
- Segments
- SQL
---
