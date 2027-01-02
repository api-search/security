---
api_specs:
- filename: spire-workload-asyncapi.yml
  format: yaml
  label: SPIRE Workload API
  slug: spire-workload-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/spire/asyncapi/spire-workload-asyncapi.yml
- filename: spire-discovery-api-openapi.yml
  format: yaml
  label: SPIRE Discovery API
  slug: spire-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spire/openapi/spire-discovery-api-openapi.yml
- filename: spire-health-api-openapi.yml
  format: yaml
  label: SPIRE Health API
  slug: spire-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spire/openapi/spire-health-api-openapi.yml
- filename: spire-keys-api-openapi.yml
  format: yaml
  label: SPIRE Keys API
  slug: spire-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spire/openapi/spire-keys-api-openapi.yml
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
  domain: spiffe.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 02:48:29 2027 GMT
  host: spiffe.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SPIRE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SPIRE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SPIRE
provider_slug: spire
slug: spire-domain-security
source_filename: spire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spiffe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:48:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spiffe.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spire/security/spire-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Authentication
- Cloud-Native
- Graduated
- Identity
- Security
- Zero Trust
---
