---
api_specs:
- filename: memberclicks-attributes-api-openapi.yml
  format: yaml
  label: MemberClicks Attributes API
  slug: memberclicks-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberclicks/openapi/memberclicks-attributes-api-openapi.yml
- filename: memberclicks-authorization-api-openapi.yml
  format: yaml
  label: MemberClicks Authorization API
  slug: memberclicks-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberclicks/openapi/memberclicks-authorization-api-openapi.yml
- filename: memberclicks-continuing-education-api-openapi.yml
  format: yaml
  label: MemberClicks Continuing Education API
  slug: memberclicks-continuing-education-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberclicks/openapi/memberclicks-continuing-education-api-openapi.yml
- filename: memberclicks-events-api-openapi.yml
  format: yaml
  label: MemberClicks Events API
  slug: memberclicks-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberclicks/openapi/memberclicks-events-api-openapi.yml
- filename: memberclicks-groups-api-openapi.yml
  format: yaml
  label: MemberClicks Groups API
  slug: memberclicks-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberclicks/openapi/memberclicks-groups-api-openapi.yml
- filename: memberclicks-profile-search-api-openapi.yml
  format: yaml
  label: MemberClicks Profile Search API
  slug: memberclicks-profile-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberclicks/openapi/memberclicks-profile-search-api-openapi.yml
- filename: memberclicks-profiles-api-openapi.yml
  format: yaml
  label: MemberClicks Profiles API
  slug: memberclicks-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberclicks/openapi/memberclicks-profiles-api-openapi.yml
- filename: memberclicks-reference-data-api-openapi.yml
  format: yaml
  label: MemberClicks Reference Data API
  slug: memberclicks-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberclicks/openapi/memberclicks-reference-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: memberclicks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 16:19:24 2027 GMT
  host: memberclicks.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 23:43:32 2027 GMT
  host: help.memberclicks.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MemberClicks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MemberClicks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MemberClicks
provider_slug: memberclicks
slug: memberclicks-domain-security
source_filename: memberclicks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: memberclicks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 16:19:24 2027 GMT\n  hsts: false\n- host: help.memberclicks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:43:32 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\ndomains:\n- domain: memberclicks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/memberclicks/security/memberclicks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Membership Management
- Association Management
- AMS
- Non-Profit
- Event
- CRM
- Personify
---
