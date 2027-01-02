---
api_specs:
- filename: hpe-authorization-api-openapi.yml
  format: yaml
  label: Hewlett Packard Enterprise Authorization API
  slug: hpe-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpe/openapi/hpe-authorization-api-openapi.yml
- filename: hpe-identity-api-openapi.yml
  format: yaml
  label: Hewlett Packard Enterprise Identity API
  slug: hpe-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpe/openapi/hpe-identity-api-openapi.yml
- filename: hpe-workspaces-api-openapi.yml
  format: yaml
  label: Hewlett Packard Enterprise Workspaces API
  slug: hpe-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpe/openapi/hpe-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hpe.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: www.hpe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 05:04:54 2027 GMT
  host: developer.greenlake.hpe.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: global.api.greenlake.hpe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hewlett Packard Enterprise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hewlett Packard Enterprise, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hewlett Packard Enterprise
provider_slug: hpe
slug: hpe-domain-security
source_filename: hpe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hpe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: null\n- host: developer.greenlake.hpe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:04:54 2027 GMT\n  hsts: false\n- host: global.api.greenlake.hpe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hpe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hpe/security/hpe-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud
- Edge to Cloud
- Infrastructure-as-a-Service
- Compute
- Storage
- Networking
- Hybrid Cloud
- Enterprise IT
- Data Center
---
