---
api_specs:
- filename: ballerina-packages-api-openapi.yml
  format: yaml
  label: Ballerina Packages API
  slug: ballerina-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballerina/openapi/ballerina-packages-api-openapi.yml
- filename: ballerina-connectors-api-openapi.yml
  format: yaml
  label: Ballerina Connectors API
  slug: ballerina-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballerina/openapi/ballerina-connectors-api-openapi.yml
- filename: ballerina-triggers-api-openapi.yml
  format: yaml
  label: Ballerina Triggers API
  slug: ballerina-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballerina/openapi/ballerina-triggers-api-openapi.yml
- filename: ballerina-docs-api-openapi.yml
  format: yaml
  label: Ballerina Docs API
  slug: ballerina-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballerina/openapi/ballerina-docs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ballerina.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 16:39:50 2027 GMT
  host: ballerina.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: central.ballerina.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: api.central.ballerina.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ballerina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ballerina, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ballerina
provider_slug: ballerina
slug: ballerina-domain-security
source_filename: ballerina-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ballerina.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 16:39:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: central.ballerina.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.central.ballerina.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ballerina.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ballerina/security/ballerina-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Integration
- Orchestration
- Open Source
- Programming Language
- Package Registry
- Developer Tools
- Code Generation
- Agent Skills
---
