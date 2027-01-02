---
api_specs:
- filename: preset-authentication-api-openapi.yml
  format: yaml
  label: Preset Authentication API
  slug: preset-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preset/openapi/preset-authentication-api-openapi.yml
- filename: preset-charts-api-openapi.yml
  format: yaml
  label: Preset Charts API
  slug: preset-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preset/openapi/preset-charts-api-openapi.yml
- filename: preset-dashboards-api-openapi.yml
  format: yaml
  label: Preset Dashboards API
  slug: preset-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preset/openapi/preset-dashboards-api-openapi.yml
- filename: preset-databases-api-openapi.yml
  format: yaml
  label: Preset Databases API
  slug: preset-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preset/openapi/preset-databases-api-openapi.yml
- filename: preset-datasets-api-openapi.yml
  format: yaml
  label: Preset Datasets API
  slug: preset-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preset/openapi/preset-datasets-api-openapi.yml
- filename: preset-sql-lab-api-openapi.yml
  format: yaml
  label: Preset SQL Lab API
  slug: preset-sql-lab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preset/openapi/preset-sql-lab-api-openapi.yml
- filename: preset-teams-api-openapi.yml
  format: yaml
  label: Preset Teams API
  slug: preset-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preset/openapi/preset-teams-api-openapi.yml
- filename: preset-workspaces-api-openapi.yml
  format: yaml
  label: Preset Workspaces API
  slug: preset-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preset/openapi/preset-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@preset.io"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: preset.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - postman
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: www.preset.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 10:26:06 2027 GMT
  host: api-docs.preset.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 23:59:59 2027 GMT
  host: api.app.preset.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Preset Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Preset, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Preset
provider_slug: preset
slug: preset-domain-security
source_filename: preset-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.preset.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.preset.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:26:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.app.preset.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: preset.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@preset.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n\
  \  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/preset/security/preset-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Intelligence
- Analytics
- Superset
- Dashboards
- Data Visualization
---
