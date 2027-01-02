---
api_specs:
- filename: ukama-exec-api-openapi.yml
  format: yaml
  label: Ukama Exec API
  slug: ukama-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-exec-api-openapi.yml
- filename: ukama-level-api-openapi.yml
  format: yaml
  label: Ukama Level API
  slug: ukama-level-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-level-api-openapi.yml
- filename: ukama-nodeinfo-api-openapi.yml
  format: yaml
  label: Ukama NodeInfo API
  slug: ukama-nodeinfo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-nodeinfo-api-openapi.yml
- filename: ukama-ready-api-openapi.yml
  format: yaml
  label: Ukama Ready API
  slug: ukama-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-ready-api-openapi.yml
- filename: ukama-terminate-api-openapi.yml
  format: yaml
  label: Ukama Terminate API
  slug: ukama-terminate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-terminate-api-openapi.yml
- filename: ukama-update-api-openapi.yml
  format: yaml
  label: Ukama Update API
  slug: ukama-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-update-api-openapi.yml
- filename: ukama-ping-api-openapi.yml
  format: yaml
  label: Ukama Ping API
  slug: ukama-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-ping-api-openapi.yml
- filename: ukama-reboot-api-openapi.yml
  format: yaml
  label: Ukama Reboot API
  slug: ukama-reboot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-reboot-api-openapi.yml
- filename: ukama-status-api-openapi.yml
  format: yaml
  label: Ukama Status API
  slug: ukama-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-status-api-openapi.yml
- filename: ukama-version-api-openapi.yml
  format: yaml
  label: Ukama Version API
  slug: ukama-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ukama.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 01:06:24 2027 GMT
  host: www.ukama.com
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
name: Ukama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ukama, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ukama
provider_slug: ukama
slug: ukama-domain-security
source_filename: ukama-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ukama.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 01:06:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ukama.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ukama/security/ukama-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Telecommunications
- LTE
- Cellular Networks
- Open Source
- Mobile Core
- Connectivity
- gRPC
- GraphQL
---
