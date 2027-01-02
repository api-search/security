---
api_specs:
- filename: disney-characters-api-openapi.yml
  format: yaml
  label: Disney API Characters API
  slug: disney-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disney/openapi/disney-characters-api-openapi.yml
- filename: disney-index-api-openapi.yml
  format: yaml
  label: Disney API Index API
  slug: disney-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disney/openapi/disney-index-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - manucastrillonm.github.io.
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: disneyapi.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 23:01:21 2027 GMT
  host: disneyapi.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 23:48:23 2027 GMT
  host: api.disneyapi.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Disney API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Disney API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Disney API
provider_slug: disney
slug: disney-domain-security
source_filename: disney-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: disneyapi.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:01:21 2027 GMT\n  hsts: false\n- host: api.disneyapi.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:48:23 2027 GMT\n  hsts: false\ndomains:\n- domain: disneyapi.dev\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - manucastrillonm.github.io.\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/disney/security/disney-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Entertainment
- Characters
- Disney
- Open Source
- Fan API
- REST
- GraphQL
---
