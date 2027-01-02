---
api_specs:
- filename: sparxx-io-openapi-generated.yml
  format: yaml
  label: spArxx.io API
  slug: sparxx-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparxx-io/openapi/_ae-authored/sparxx-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sparxx.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Mar 18 20:47:22 2027 GMT
  host: sparxx.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: spArxx.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for spArxx.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: spArxx.io
provider_slug: sparxx-io
slug: sparxx-io-domain-security
source_filename: sparxx-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sparxx.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 20:47:22 2027 GMT\n  hsts: false\ndomains:\n- domain: sparxx.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sparxx-io/security/sparxx-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
