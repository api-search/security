---
api_specs:
- filename: viberaven-dev-github-stars-api-openapi.yml
  format: yaml
  label: VibeRaven Github Stars API
  slug: viberaven-dev-github-stars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-github-stars-api-openapi.yml
- filename: viberaven-dev-p-api-openapi.yml
  format: yaml
  label: VibeRaven P API
  slug: viberaven-dev-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-p-api-openapi.yml
- filename: viberaven-dev-proofs-api-openapi.yml
  format: yaml
  label: VibeRaven Proofs API
  slug: viberaven-dev-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-proofs-api-openapi.yml
- filename: viberaven-dev-reports-api-openapi.yml
  format: yaml
  label: VibeRaven Reports API
  slug: viberaven-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-reports-api-openapi.yml
- filename: viberaven-dev-well-known-api-openapi.yml
  format: yaml
  label: VibeRaven .well Known API
  slug: viberaven-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viberaven-dev/openapi/viberaven-dev-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: viberaven.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 16:12:25 2027 GMT
  host: viberaven.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VibeRaven Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VibeRaven, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VibeRaven
provider_slug: viberaven-dev
slug: viberaven-dev-domain-security
source_filename: viberaven-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: viberaven.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:12:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: viberaven.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/viberaven-dev/security/viberaven-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Open Source
- Production Layer
- CLI
- Security
---
