---
api_specs:
- filename: siteborne-net-benchmarks-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Benchmarks API
  slug: siteborne-net-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-benchmarks-api-openapi.yml
- filename: siteborne-net-catalog-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Catalog API
  slug: siteborne-net-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-catalog-api-openapi.yml
- filename: siteborne-net-health-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Health API
  slug: siteborne-net-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-health-api-openapi.yml
- filename: siteborne-net-paid-services-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Paid Services API
  slug: siteborne-net-paid-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-paid-services-api-openapi.yml
- filename: siteborne-net-ready-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Ready API
  slug: siteborne-net-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-ready-api-openapi.yml
- filename: siteborne-net-release-3-candidate-services-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Release 3 Candidate Services API
  slug: siteborne-net-release-3-candidate-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-release-3-candidate-services-api-openapi.yml
- filename: siteborne-net-schemas-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Schemas API
  slug: siteborne-net-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-schemas-api-openapi.yml
- filename: siteborne-net-services-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Services API
  slug: siteborne-net-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-services-api-openapi.yml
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
  domain: siteborne.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 07:31:22 2027 GMT
  host: siteborne.net
  hsts: false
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
- cert_expires: Feb 12 03:27:17 2027 GMT
  host: utility.siteborne.net
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SITEBORNE Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SITEBORNE Network, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SITEBORNE Network
provider_slug: siteborne-net
slug: siteborne-net-domain-security
source_filename: siteborne-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siteborne.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:31:22 2027 GMT\n  hsts: false\n- host: utility.siteborne.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:27:17 2027 GMT\n  hsts: false\ndomains:\n- domain: siteborne.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siteborne-net/security/siteborne-net-domain-security.yml
summary_line: TLSv1.3
tags:
- Contracts
- Schema
- Documentation
- Autonomous Systems
- Developer Platform
- Networks
- Machine-Discovery
---
