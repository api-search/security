---
api_specs:
- filename: unibright-account-api-openapi.yml
  format: yaml
  label: Unibright Account API
  slug: unibright-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-account-api-openapi.yml
- filename: unibright-notarizations-api-openapi.yml
  format: yaml
  label: Unibright Notarizations API
  slug: unibright-notarizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-notarizations-api-openapi.yml
- filename: unibright-synctree-api-openapi.yml
  format: yaml
  label: Unibright Sync Tree API
  slug: unibright-synctree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-synctree-api-openapi.yml
- filename: unibright-verifications-api-openapi.yml
  format: yaml
  label: Unibright Verifications API
  slug: unibright-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-verifications-api-openapi.yml
- filename: unibright-work-groups-api-openapi.yml
  format: yaml
  label: Unibright Work Groups API
  slug: unibright-work-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unibright/openapi/unibright-work-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unibright.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 18 23:32:43 2027 GMT
  host: www.unibright.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 10:02:13 2027 GMT
  host: one.unibright.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Unibright Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unibright, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Unibright
provider_slug: unibright
slug: unibright-domain-security
source_filename: unibright-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unibright.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 23:32:43 2027 GMT\n  hsts: false\n- host: one.unibright.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:02:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unibright.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unibright/security/unibright-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Enterprise Blockchain
- Notarization
- Process Synchronization
- Verification
- Supply Chain
- Ethereum
---
