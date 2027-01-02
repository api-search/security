---
api_specs:
- filename: remotebuilders-io-openapi-generated.yml
  format: yaml
  label: Remote Builders API
  slug: remotebuilders-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remotebuilders-io/openapi/_ae-authored/remotebuilders-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: remotebuilders.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 25 16:45:57 2027 GMT
  host: remotebuilders.io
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
name: Remote Builders Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Remote Builders, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Remote Builders
provider_slug: remotebuilders-io
slug: remotebuilders-io-domain-security
source_filename: remotebuilders-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remotebuilders.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 16:45:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: remotebuilders.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remotebuilders-io/security/remotebuilders-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Community
- RemoteWork
- AI
- Founders
- Podcast
---
