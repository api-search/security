---
api_specs:
- filename: buildpacks-io-buildpacks-api-openapi.yml
  format: yaml
  label: buildpacks-io Buildpacks API
  slug: buildpacks-io-buildpacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpacks-io/openapi/buildpacks-io-buildpacks-api-openapi.yml
- filename: buildpacks-io-search-api-openapi.yml
  format: yaml
  label: buildpacks-io Search API
  slug: buildpacks-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpacks-io/openapi/buildpacks-io-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buildpacks.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 16:25:51 2027 GMT
  host: www.buildpacks.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 16:25:51 2027 GMT
  host: buildpacks.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 11:13:00 2027 GMT
  host: registry.buildpacks.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Buildpacks Io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Buildpacks Io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Buildpacks Io
provider_slug: buildpacks-io
slug: buildpacks-io-domain-security
source_filename: buildpacks-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.buildpacks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 16:25:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: buildpacks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 16:25:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: registry.buildpacks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 11:13:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: buildpacks.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildpacks-io/security/buildpacks-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud Native Buildpacks
- Container Images
- Build Automation
- CNCF
- Open Source
- Developer Tools
- OCI
- Specification
- Supply Chain
- Registry
---
