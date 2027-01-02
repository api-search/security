---
api_specs:
- filename: syncthing-openapi-generated.yml
  format: yaml
  label: Syncthing API
  slug: syncthing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syncthing/openapi/_ae-authored/syncthing-openapi-generated.yml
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
  domain: syncthing.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 28 05:55:53 2027 GMT
  host: syncthing.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 02:39:20 2027 GMT
  host: docs.syncthing.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Syncthing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Syncthing, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Syncthing
provider_slug: syncthing
slug: syncthing-domain-security
source_filename: syncthing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: syncthing.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:55:53 2027 GMT\n  hsts: false\n- host: docs.syncthing.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 02:39:20 2027 GMT\n  hsts: false\ndomains:\n- domain: syncthing.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/syncthing/security/syncthing-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- File Synchronization
- Open Source
- Cross-Platform
- Encryption
- Peer-to-Peer
---
