---
api_specs:
- filename: gospotcheck-asyncjobs-api-openapi.yml
  format: yaml
  label: GoSpotCheck AsyncJobs API
  slug: gospotcheck-asyncjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-asyncjobs-api-openapi.yml
- filename: gospotcheck-catalogs-api-openapi.yml
  format: yaml
  label: GoSpotCheck Catalogs API
  slug: gospotcheck-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-catalogs-api-openapi.yml
- filename: gospotcheck-customviews-api-openapi.yml
  format: yaml
  label: GoSpotCheck CustomViews API
  slug: gospotcheck-customviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-customviews-api-openapi.yml
- filename: gospotcheck-missionresponses-api-openapi.yml
  format: yaml
  label: GoSpotCheck MissionResponses API
  slug: gospotcheck-missionresponses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-missionresponses-api-openapi.yml
- filename: gospotcheck-missions-api-openapi.yml
  format: yaml
  label: GoSpotCheck Missions API
  slug: gospotcheck-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-missions-api-openapi.yml
- filename: gospotcheck-placegroups-api-openapi.yml
  format: yaml
  label: GoSpotCheck PlaceGroups API
  slug: gospotcheck-placegroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-placegroups-api-openapi.yml
- filename: gospotcheck-places-api-openapi.yml
  format: yaml
  label: GoSpotCheck Places API
  slug: gospotcheck-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-places-api-openapi.yml
- filename: gospotcheck-taskresponses-api-openapi.yml
  format: yaml
  label: GoSpotCheck TaskResponses API
  slug: gospotcheck-taskresponses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-taskresponses-api-openapi.yml
- filename: gospotcheck-tasks-api-openapi.yml
  format: yaml
  label: GoSpotCheck Tasks API
  slug: gospotcheck-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-tasks-api-openapi.yml
- filename: gospotcheck-teams-api-openapi.yml
  format: yaml
  label: GoSpotCheck Teams API
  slug: gospotcheck-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-teams-api-openapi.yml
- filename: gospotcheck-userplaceassignments-api-openapi.yml
  format: yaml
  label: GoSpotCheck UserPlaceAssignments API
  slug: gospotcheck-userplaceassignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-userplaceassignments-api-openapi.yml
- filename: gospotcheck-users-api-openapi.yml
  format: yaml
  label: GoSpotCheck Users API
  slug: gospotcheck-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-users-api-openapi.yml
- filename: gospotcheck-catalog-items-api-openapi.yml
  format: yaml
  label: GoSpotCheck Catalog Items API
  slug: gospotcheck-catalog-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gospotcheck/openapi/gospotcheck-catalog-items-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gospotcheck.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apiary.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 24 12:41:43 2027 GMT
  host: gospotcheck.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: gsc.docs.apiary.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 19:52:28 2027 GMT
  host: api.gospotcheck.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GoSpotCheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoSpotCheck, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GoSpotCheck
provider_slug: gospotcheck
slug: gospotcheck-domain-security
source_filename: gospotcheck-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gospotcheck.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:41:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gsc.docs.apiary.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: api.gospotcheck.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:52:28 2027 GMT\n  hsts: null\ndomains:\n- domain: gospotcheck.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apiary.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gospotcheck/security/gospotcheck-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Retail Execution
- Field Service Management
- Data Collection
- Surveys
- Merchandising
- Consumer Packaged Goods
- Mobile
---
