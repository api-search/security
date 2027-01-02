---
api_specs:
- filename: api-blueprint-composer-api-openapi.yml
  format: yaml
  label: API Blueprint Composer API
  slug: api-blueprint-composer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-blueprint/openapi/api-blueprint-composer-api-openapi.yml
- filename: api-blueprint-parser-api-openapi.yml
  format: yaml
  label: API Blueprint Parser API
  slug: api-blueprint-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-blueprint/openapi/api-blueprint-parser-api-openapi.yml
- filename: api-blueprint-service-root-api-openapi.yml
  format: yaml
  label: API Blueprint Service Root API
  slug: api-blueprint-service-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-blueprint/openapi/api-blueprint-service-root-api-openapi.yml
- filename: api-blueprint-transform-api-openapi.yml
  format: yaml
  label: API Blueprint Transform API
  slug: api-blueprint-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-blueprint/openapi/api-blueprint-transform-api-openapi.yml
- filename: api-blueprint-validate-api-openapi.yml
  format: yaml
  label: API Blueprint Validate API
  slug: api-blueprint-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-blueprint/openapi/api-blueprint-validate-api-openapi.yml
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
  domain: apiblueprint.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 18:27:19 2027 GMT
  host: apiblueprint.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.apiblueprint.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: API Blueprint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API Blueprint, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: API Blueprint
provider_slug: api-blueprint
slug: api-blueprint-domain-security
source_filename: api-blueprint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiblueprint.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:27:19 2027 GMT\n  hsts: false\n- host: api.apiblueprint.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: apiblueprint.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api-blueprint/security/api-blueprint-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Design
- Specification Language
- Markdown
- Documentation
- API Description Language
- Parsing
- Open Source
- Developer Tools
---
