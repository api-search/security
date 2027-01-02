---
api_specs:
- filename: metabase-cards-api-openapi.yml
  format: yaml
  label: Metabase Cards API
  slug: metabase-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-cards-api-openapi.yml
- filename: metabase-collections-api-openapi.yml
  format: yaml
  label: Metabase Collections API
  slug: metabase-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-collections-api-openapi.yml
- filename: metabase-dashboards-api-openapi.yml
  format: yaml
  label: Metabase Dashboards API
  slug: metabase-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-dashboards-api-openapi.yml
- filename: metabase-databases-api-openapi.yml
  format: yaml
  label: Metabase Databases API
  slug: metabase-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-databases-api-openapi.yml
- filename: metabase-datasets-api-openapi.yml
  format: yaml
  label: Metabase Datasets API
  slug: metabase-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-datasets-api-openapi.yml
- filename: metabase-permissions-api-openapi.yml
  format: yaml
  label: Metabase Permissions API
  slug: metabase-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-permissions-api-openapi.yml
- filename: metabase-search-api-openapi.yml
  format: yaml
  label: Metabase Search API
  slug: metabase-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-search-api-openapi.yml
- filename: metabase-sessions-api-openapi.yml
  format: yaml
  label: Metabase Sessions API
  slug: metabase-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-sessions-api-openapi.yml
- filename: metabase-settings-api-openapi.yml
  format: yaml
  label: Metabase Settings API
  slug: metabase-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-settings-api-openapi.yml
- filename: metabase-users-api-openapi.yml
  format: yaml
  label: Metabase Users API
  slug: metabase-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabase/openapi/metabase-users-api-openapi.yml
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
  domain: metabase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: your-metabase-instance.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 01:57:03 2027 GMT
  host: www.metabase.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-metabase-instance.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Metabase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metabase, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Metabase
provider_slug: metabase
slug: metabase-domain-security
source_filename: metabase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metabase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 01:57:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: your-metabase-instance.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: metabase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-metabase-instance.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/metabase/security/metabase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Metabase
- Analytics
- Business Intelligence
- Dashboards
- Data Visualization
- Open Source
- SQL
---
