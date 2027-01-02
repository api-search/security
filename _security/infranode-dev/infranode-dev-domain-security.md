---
api_specs:
- filename: infranode-dev-cities-api-openapi.yml
  format: yaml
  label: InfraNode Cities API
  slug: infranode-dev-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-cities-api-openapi.yml
- filename: infranode-dev-compare-api-openapi.yml
  format: yaml
  label: InfraNode Compare API
  slug: infranode-dev-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-compare-api-openapi.yml
- filename: infranode-dev-live-api-openapi.yml
  format: yaml
  label: InfraNode Live API
  slug: infranode-dev-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-live-api-openapi.yml
- filename: infranode-dev-meta-api-openapi.yml
  format: yaml
  label: InfraNode Meta API
  slug: infranode-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-meta-api-openapi.yml
- filename: infranode-dev-stations-api-openapi.yml
  format: yaml
  label: InfraNode Stations API
  slug: infranode-dev-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-stations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: infranode.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - postman
hosts:
- cert_expires: Mar  6 10:16:47 2027 GMT
  host: infranode.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: InfraNode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InfraNode, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: InfraNode
provider_slug: infranode-dev
slug: infranode-dev-domain-security
source_filename: infranode-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infranode.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:16:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: infranode.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infranode-dev/security/infranode-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Open Data
- Germany
- Cities
- Public APIs
- MCP
- Weather
- Transit
---
