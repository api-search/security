---
api_specs:
- filename: tableaux-de-bord-alerting-api-openapi.yml
  format: yaml
  label: Tableaux De Bord Alerting API
  slug: tableaux-de-bord-alerting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableaux-de-bord/openapi/tableaux-de-bord-alerting-api-openapi.yml
- filename: tableaux-de-bord-annotations-api-openapi.yml
  format: yaml
  label: Tableaux De Bord Annotations API
  slug: tableaux-de-bord-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableaux-de-bord/openapi/tableaux-de-bord-annotations-api-openapi.yml
- filename: tableaux-de-bord-dashboards-api-openapi.yml
  format: yaml
  label: Tableaux De Bord Dashboards API
  slug: tableaux-de-bord-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableaux-de-bord/openapi/tableaux-de-bord-dashboards-api-openapi.yml
- filename: tableaux-de-bord-folders-api-openapi.yml
  format: yaml
  label: Tableaux De Bord Folders API
  slug: tableaux-de-bord-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableaux-de-bord/openapi/tableaux-de-bord-folders-api-openapi.yml
- filename: tableaux-de-bord-organizations-api-openapi.yml
  format: yaml
  label: Tableaux De Bord Organizations API
  slug: tableaux-de-bord-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableaux-de-bord/openapi/tableaux-de-bord-organizations-api-openapi.yml
- filename: tableaux-de-bord-teams-api-openapi.yml
  format: yaml
  label: Tableaux De Bord Teams API
  slug: tableaux-de-bord-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableaux-de-bord/openapi/tableaux-de-bord-teams-api-openapi.yml
- filename: tableaux-de-bord-users-api-openapi.yml
  format: yaml
  label: Tableaux De Bord Users API
  slug: tableaux-de-bord-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableaux-de-bord/openapi/tableaux-de-bord-users-api-openapi.yml
- filename: tableaux-de-bord-data-sources-api-openapi.yml
  format: yaml
  label: Tableaux De Bord Data Sources API
  slug: tableaux-de-bord-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableaux-de-bord/openapi/tableaux-de-bord-data-sources-api-openapi.yml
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
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: grafana.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tableaux De Bord Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tableaux De Bord, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tableaux De Bord
provider_slug: tableaux-de-bord
slug: tableaux-de-bord-domain-security
source_filename: tableaux-de-bord-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metabase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 01:57:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: your-metabase-instance.com\n  https_record:\n    present: false\n  https: false\n- host: grafana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: metabase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-metabase-instance.com\n  dnssec: false\n  caa: []\n\
  \  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tableaux-de-bord/security/tableaux-de-bord-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Dashboards
- Business Intelligence
- Analytics
- Data Visualization
- Monitoring
- Grafana
- Metabase
---
