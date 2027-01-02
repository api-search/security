---
api_specs:
- filename: openfga-assertions-api-openapi.yml
  format: yaml
  label: OpenFGA Assertions API
  slug: openfga-assertions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfga/openapi/openfga-assertions-api-openapi.yml
- filename: openfga-authorization-models-api-openapi.yml
  format: yaml
  label: OpenFGA Authorization Models API
  slug: openfga-authorization-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfga/openapi/openfga-authorization-models-api-openapi.yml
- filename: openfga-authzenservice-api-openapi.yml
  format: yaml
  label: OpenFGA AuthZenService API
  slug: openfga-authzenservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfga/openapi/openfga-authzenservice-api-openapi.yml
- filename: openfga-relationship-queries-api-openapi.yml
  format: yaml
  label: OpenFGA Relationship Queries API
  slug: openfga-relationship-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfga/openapi/openfga-relationship-queries-api-openapi.yml
- filename: openfga-relationship-tuples-api-openapi.yml
  format: yaml
  label: OpenFGA Relationship Tuples API
  slug: openfga-relationship-tuples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfga/openapi/openfga-relationship-tuples-api-openapi.yml
- filename: openfga-stores-api-openapi.yml
  format: yaml
  label: OpenFGA Stores API
  slug: openfga-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfga/openapi/openfga-stores-api-openapi.yml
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
  domain: openfga.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 03:56:36 2027 GMT
  host: www.openfga.dev
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 27 03:56:36 2027 GMT
  host: openfga.dev
  hsts: true
  hsts_max_age: 63072000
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
name: OpenFGA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenFGA, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenFGA
provider_slug: openfga
slug: openfga-domain-security
source_filename: openfga-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openfga.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:56:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: openfga.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:56:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: openfga.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openfga/security/openfga-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Access Control
- Authorization
- Cloud-Native
- Fine-Grained
- Incubating
- Zanzibar
---
