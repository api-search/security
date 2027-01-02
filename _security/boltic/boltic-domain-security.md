---
api_specs:
- filename: boltic-certificates-api-openapi.yml
  format: yaml
  label: Boltic Certificates API
  slug: boltic-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-certificates-api-openapi.yml
- filename: boltic-consumers-api-openapi.yml
  format: yaml
  label: Boltic Consumers API
  slug: boltic-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-consumers-api-openapi.yml
- filename: boltic-destinations-api-openapi.yml
  format: yaml
  label: Boltic Destinations API
  slug: boltic-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-destinations-api-openapi.yml
- filename: boltic-events-api-openapi.yml
  format: yaml
  label: Boltic Events API
  slug: boltic-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-events-api-openapi.yml
- filename: boltic-executions-api-openapi.yml
  format: yaml
  label: Boltic Executions API
  slug: boltic-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-executions-api-openapi.yml
- filename: boltic-plugins-api-openapi.yml
  format: yaml
  label: Boltic Plugins API
  slug: boltic-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-plugins-api-openapi.yml
- filename: boltic-routes-api-openapi.yml
  format: yaml
  label: Boltic Routes API
  slug: boltic-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-routes-api-openapi.yml
- filename: boltic-services-api-openapi.yml
  format: yaml
  label: Boltic Services API
  slug: boltic-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-services-api-openapi.yml
- filename: boltic-stream-sources-api-openapi.yml
  format: yaml
  label: Boltic Stream Sources API
  slug: boltic-stream-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-stream-sources-api-openapi.yml
- filename: boltic-triggers-api-openapi.yml
  format: yaml
  label: Boltic Triggers API
  slug: boltic-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-triggers-api-openapi.yml
- filename: boltic-workflows-api-openapi.yml
  format: yaml
  label: Boltic Workflows API
  slug: boltic-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltic/openapi/boltic-workflows-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boltic.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
hosts:
- cert_expires: Feb  8 21:50:55 2027 GMT
  host: www.boltic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 23 15:33:01 2027 GMT
  host: docs.boltic.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 06:33:19 2027 GMT
  host: gateway.boltic.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Boltic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boltic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Boltic
provider_slug: boltic
slug: boltic-domain-security
source_filename: boltic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.boltic.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:50:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.boltic.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:33:01 2027 GMT\n  hsts: false\n- host: gateway.boltic.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:33:19 2027 GMT\n  hsts: null\ndomains:\n- domain: boltic.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boltic/security/boltic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Data Sync
- Gateways
- No-Code
- Streaming
- Workflows
---
