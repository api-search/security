---
api_specs:
- filename: nascar-companies-api-openapi.yml
  format: yaml
  label: NASCAR Companies API
  slug: nascar-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-companies-api-openapi.yml
- filename: nascar-drivers-api-openapi.yml
  format: yaml
  label: NASCAR Drivers API
  slug: nascar-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-drivers-api-openapi.yml
- filename: nascar-entrylist-api-openapi.yml
  format: yaml
  label: NASCAR EntryList API
  slug: nascar-entrylist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-entrylist-api-openapi.yml
- filename: nascar-inspection-api-openapi.yml
  format: yaml
  label: NASCAR Inspection API
  slug: nascar-inspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-inspection-api-openapi.yml
- filename: nascar-live-api-openapi.yml
  format: yaml
  label: NASCAR Live API
  slug: nascar-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-live-api-openapi.yml
- filename: nascar-points-api-openapi.yml
  format: yaml
  label: NASCAR Points API
  slug: nascar-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-points-api-openapi.yml
- filename: nascar-races-api-openapi.yml
  format: yaml
  label: NASCAR Races API
  slug: nascar-races-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-races-api-openapi.yml
- filename: nascar-series-api-openapi.yml
  format: yaml
  label: NASCAR Series API
  slug: nascar-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-series-api-openapi.yml
- filename: nascar-stats-api-openapi.yml
  format: yaml
  label: NASCAR Stats API
  slug: nascar-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-stats-api-openapi.yml
- filename: nascar-tracks-api-openapi.yml
  format: yaml
  label: NASCAR Tracks API
  slug: nascar-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-tracks-api-openapi.yml
- filename: nascar-tracktemp-api-openapi.yml
  format: yaml
  label: NASCAR TrackTemp API
  slug: nascar-tracktemp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-tracktemp-api-openapi.yml
- filename: nascar-weekend-api-openapi.yml
  format: yaml
  label: NASCAR Weekend API
  slug: nascar-weekend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nascar/openapi/nascar-weekend-api-openapi.yml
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
  domain: nascar.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - openai
hosts:
- cert_expires: Feb  7 09:37:10 2027 GMT
  host: www.nascar.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 12:18:33 2027 GMT
  host: feed.nascar.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NASCAR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NASCAR, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NASCAR
provider_slug: nascar
slug: nascar-domain-security
source_filename: nascar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nascar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 09:37:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: feed.nascar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  5 12:18:33 2027 GMT\n  hsts: false\ndomains:\n- domain: nascar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nascar/security/nascar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Auto Racing
- Sports
- Stock Cars
- Motorsports
- Race Results
- Schedule
---
