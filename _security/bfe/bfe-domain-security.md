---
api_specs:
- filename: bfe-debug-api-openapi.yml
  format: yaml
  label: BFE Debug API
  slug: bfe-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bfe/openapi/bfe-debug-api-openapi.yml
- filename: bfe-monitor-api-openapi.yml
  format: yaml
  label: BFE Monitor API
  slug: bfe-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bfe/openapi/bfe-monitor-api-openapi.yml
- filename: bfe-reload-api-openapi.yml
  format: yaml
  label: BFE Reload API
  slug: bfe-reload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bfe/openapi/bfe-reload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bfe-networks.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 05:59:36 2027 GMT
  host: bfe-networks.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 23:06:22 2027 GMT
  host: www.bfe-networks.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BFE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BFE, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: BFE
provider_slug: bfe
slug: bfe-domain-security
source_filename: bfe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bfe-networks.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:59:36 2027 GMT\n  hsts: false\n- host: www.bfe-networks.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:06:22 2027 GMT\n  hsts: false\ndomains:\n- domain: bfe-networks.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bfe/security/bfe-domain-security.yml
summary_line: TLSv1.3
tags:
- Load Balancer
- Networking
- Open Source
- Traffic Management
- CNCF
- Baidu
---
