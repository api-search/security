---
api_specs:
- filename: amazon-entity-resolution-matchingworkflows-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Matchingworkflows API
  slug: amazon-entity-resolution-matchingworkflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-matchingworkflows-api-openapi.yml
- filename: amazon-entity-resolution-schemas-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Schemas API
  slug: amazon-entity-resolution-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-schemas-api-openapi.yml
- filename: amazon-entity-resolution-tags-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Tags API
  slug: amazon-entity-resolution-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-tags-api-openapi.yml
- filename: amazon-entity-resolution-idmappingworkflows-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Idmappingworkflows API
  slug: amazon-entity-resolution-idmappingworkflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-idmappingworkflows-api-openapi.yml
- filename: amazon-entity-resolution-idnamespaces-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Idnamespaces API
  slug: amazon-entity-resolution-idnamespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-idnamespaces-api-openapi.yml
- filename: amazon-entity-resolution-jobs-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Jobs API
  slug: amazon-entity-resolution-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-jobs-api-openapi.yml
- filename: amazon-entity-resolution-operations-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Operations API
  slug: amazon-entity-resolution-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-operations-api-openapi.yml
- filename: amazon-entity-resolution-policies-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Policies API
  slug: amazon-entity-resolution-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-policies-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: entityresolution.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Entity Resolution Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Entity Resolution, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Entity Resolution
provider_slug: amazon-entity-resolution
slug: amazon-entity-resolution-domain-security
source_filename: amazon-entity-resolution-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: entityresolution.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-entity-resolution/security/amazon-entity-resolution-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Data Integration
- Data Matching
- Entity Resolution
- Machine Learning
---
