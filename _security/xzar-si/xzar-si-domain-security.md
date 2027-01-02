---
api_specs:
- filename: xzar-si-account-api-openapi.yml
  format: yaml
  label: Xzar Network Account API
  slug: xzar-si-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xzar-si/openapi/xzar-si-account-api-openapi.yml
- filename: xzar-si-requests-api-openapi.yml
  format: yaml
  label: Xzar Network Requests API
  slug: xzar-si-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xzar-si/openapi/xzar-si-requests-api-openapi.yml
- filename: xzar-si-tasks-api-openapi.yml
  format: yaml
  label: Xzar Network Tasks API
  slug: xzar-si-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xzar-si/openapi/xzar-si-tasks-api-openapi.yml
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
  domain: xzar.si
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 23:34:17 2027 GMT
  host: xzar.si
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:55:29 2027 GMT
  host: api.xzar.si
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Xzar Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xzar Network, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Xzar Network
provider_slug: xzar-si
slug: xzar-si-domain-security
source_filename: xzar-si-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xzar.si\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:34:17 2027 GMT\n  hsts: false\n- host: api.xzar.si\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:55:29 2027 GMT\n  hsts: false\ndomains:\n- domain: xzar.si\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xzar-si/security/xzar-si-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Privacy
- Automotive
- Guides
- Artificial Intelligence
- Business
---
