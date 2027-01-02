---
api_specs:
- filename: entitysport-authentication-api-openapi.yml
  format: yaml
  label: Entity Sport Authentication API
  slug: entitysport-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitysport/openapi/entitysport-authentication-api-openapi.yml
- filename: entitysport-competitions-api-openapi.yml
  format: yaml
  label: Entity Sport Competitions API
  slug: entitysport-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitysport/openapi/entitysport-competitions-api-openapi.yml
- filename: entitysport-fantasy-api-openapi.yml
  format: yaml
  label: Entity Sport Fantasy API
  slug: entitysport-fantasy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitysport/openapi/entitysport-fantasy-api-openapi.yml
- filename: entitysport-matches-api-openapi.yml
  format: yaml
  label: Entity Sport Matches API
  slug: entitysport-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitysport/openapi/entitysport-matches-api-openapi.yml
- filename: entitysport-odds-api-openapi.yml
  format: yaml
  label: Entity Sport Odds API
  slug: entitysport-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitysport/openapi/entitysport-odds-api-openapi.yml
- filename: entitysport-players-api-openapi.yml
  format: yaml
  label: Entity Sport Players API
  slug: entitysport-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitysport/openapi/entitysport-players-api-openapi.yml
- filename: entitysport-scorecards-api-openapi.yml
  format: yaml
  label: Entity Sport Scorecards API
  slug: entitysport-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitysport/openapi/entitysport-scorecards-api-openapi.yml
- filename: entitysport-teams-api-openapi.yml
  format: yaml
  label: Entity Sport Teams API
  slug: entitysport-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitysport/openapi/entitysport-teams-api-openapi.yml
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
  domain: entitysport.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 10:01:52 2027 GMT
  host: www.entitysport.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 04:01:48 2027 GMT
  host: www.doc.entitysport.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 04:19:50 2027 GMT
  host: restapi.entitysport.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Entity Sport Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Entity Sport, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Entity Sport
provider_slug: entitysport
slug: entitysport-domain-security
source_filename: entitysport-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.entitysport.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 10:01:52 2027 GMT\n  hsts: false\n- host: www.doc.entitysport.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:01:48 2027 GMT\n  hsts: false\n- host: restapi.entitysport.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:19:50 2027 GMT\n  hsts: false\ndomains:\n- domain: entitysport.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/entitysport/security/entitysport-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports Data
- Cricket
- Live Scores
- Fantasy
- Odds
---
