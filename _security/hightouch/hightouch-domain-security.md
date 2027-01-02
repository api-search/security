---
api_specs:
- filename: hightouch-sources-api-openapi.yml
  format: yaml
  label: Hightouch Sources API
  slug: hightouch-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-sources-api-openapi.yml
- filename: hightouch-models-api-openapi.yml
  format: yaml
  label: Hightouch Models API
  slug: hightouch-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-models-api-openapi.yml
- filename: hightouch-destinations-api-openapi.yml
  format: yaml
  label: Hightouch Destinations API
  slug: hightouch-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-destinations-api-openapi.yml
- filename: hightouch-syncs-api-openapi.yml
  format: yaml
  label: Hightouch Syncs API
  slug: hightouch-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-syncs-api-openapi.yml
- filename: hightouch-campaigns-api-openapi.yml
  format: yaml
  label: Hightouch Campaigns API
  slug: hightouch-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-campaigns-api-openapi.yml
- filename: hightouch-events-api-openapi.yml
  format: yaml
  label: Hightouch Events API
  slug: hightouch-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-events-api-openapi.yml
- filename: hightouch-decision-engine-api-openapi.yml
  format: yaml
  label: Hightouch Decision Engine API
  slug: hightouch-decision-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-decision-engine-api-openapi.yml
- filename: hightouch-id-graphs-api-openapi.yml
  format: yaml
  label: Hightouch Id Graphs API
  slug: hightouch-id-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-id-graphs-api-openapi.yml
- filename: hightouch-idr-api-openapi.yml
  format: yaml
  label: Hightouch Idr API
  slug: hightouch-idr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-idr-api-openapi.yml
- filename: hightouch-sync-sequences-api-openapi.yml
  format: yaml
  label: Hightouch Sync Sequences API
  slug: hightouch-sync-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-sync-sequences-api-openapi.yml
- filename: hightouch-signups-api-openapi.yml
  format: yaml
  label: Hightouch Signups API
  slug: hightouch-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-signups-api-openapi.yml
- filename: hightouch-sync-templates-api-openapi.yml
  format: yaml
  label: Hightouch Sync Templates API
  slug: hightouch-sync-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hightouch/openapi/hightouch-sync-templates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hightouch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 00:49:19 2027 GMT
  host: hightouch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: api.hightouch.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hightouch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hightouch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hightouch
provider_slug: hightouch
slug: hightouch-domain-security
source_filename: hightouch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hightouch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:49:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hightouch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hightouch.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hightouch/security/hightouch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CDP
- Data Activation
- Reverse ETL
- Audience Management
- Identity Resolution
- Event Collection
- Marketing
- Advertising
- AI Agents
- Data Warehouse
- A2A
- Customer Data Platform
---
