---
api_specs:
- filename: radiant-earth-accounts-api-openapi.yml
  format: yaml
  label: Radiant Earth Accounts API
  slug: radiant-earth-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-accounts-api-openapi.yml
- filename: radiant-earth-api-keys-api-openapi.yml
  format: yaml
  label: Radiant Earth API Keys API
  slug: radiant-earth-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-api-keys-api-openapi.yml
- filename: radiant-earth-authentication-api-openapi.yml
  format: yaml
  label: Radiant Earth Authentication API
  slug: radiant-earth-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-authentication-api-openapi.yml
- filename: radiant-earth-data-connections-api-openapi.yml
  format: yaml
  label: Radiant Earth Data Connections API
  slug: radiant-earth-data-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-data-connections-api-openapi.yml
- filename: radiant-earth-memberships-api-openapi.yml
  format: yaml
  label: Radiant Earth Memberships API
  slug: radiant-earth-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-memberships-api-openapi.yml
- filename: radiant-earth-repositories-api-openapi.yml
  format: yaml
  label: Radiant Earth Repositories API
  slug: radiant-earth-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/radiant-earth/openapi/radiant-earth-repositories-api-openapi.yml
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
  domain: radiant.earth
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: source.coop
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 03:01:31 2027 GMT
  host: radiant.earth
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 01:12:49 2027 GMT
  host: api.docs.source.coop
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 15:42:57 2027 GMT
  host: source.coop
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
name: Radiant Earth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Radiant Earth, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Radiant Earth
provider_slug: radiant-earth
slug: radiant-earth-domain-security
source_filename: radiant-earth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: radiant.earth\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:01:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.docs.source.coop\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 01:12:49 2027 GMT\n  hsts: false\n- host: source.coop\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:42:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: radiant.earth\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: source.coop\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/radiant-earth/security/radiant-earth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Non-Profit
- Open Data
- Geospatial
- Earth Observation
- Cloud-Native Geospatial
- STAC
- Data Publishing
---
