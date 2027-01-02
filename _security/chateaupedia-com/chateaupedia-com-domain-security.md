---
api_specs:
- filename: chateaupedia-com-openapi-generated.yml
  format: yaml
  label: Chateaupedia API
  slug: chateaupedia-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chateaupedia-com/openapi/_ae-authored/chateaupedia-com-openapi-generated.yml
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
  domain: chateaupedia.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 06:33:32 2027 GMT
  host: chateaupedia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chateaupedia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chateaupedia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Chateaupedia
provider_slug: chateaupedia-com
slug: chateaupedia-com-domain-security
source_filename: chateaupedia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chateaupedia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 06:33:32 2027 GMT\n  hsts: null\ndomains:\n- domain: chateaupedia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chateaupedia-com/security/chateaupedia-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Castles
- Tourism
- Travel
- Cultural Heritage
- Open Data
- Directory
- France
- Germany
---
