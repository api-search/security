---
api_specs:
- filename: northflank-jobs-api-openapi.yml
  format: yaml
  label: Northflank Jobs API
  slug: northflank-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northflank/openapi/northflank-jobs-api-openapi.yml
- filename: northflank-projects-api-openapi.yml
  format: yaml
  label: Northflank Projects API
  slug: northflank-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northflank/openapi/northflank-projects-api-openapi.yml
- filename: northflank-services-api-openapi.yml
  format: yaml
  label: Northflank Services API
  slug: northflank-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northflank/openapi/northflank-services-api-openapi.yml
- filename: northflank-add-ons-api-openapi.yml
  format: yaml
  label: Northflank Add Ons API
  slug: northflank-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/northflank/openapi/northflank-add-ons-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - lb.northflank.com.
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: northflank.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - postman
hosts:
- cert_expires: Feb  4 14:59:12 2027 GMT
  host: northflank.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 14:59:12 2027 GMT
  host: api.northflank.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Northflank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Northflank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Northflank
provider_slug: northflank
slug: northflank-domain-security
source_filename: northflank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: northflank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:59:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.northflank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:59:12 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: northflank.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - lb.northflank.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/northflank/security/northflank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud Deployment
- Developer Experience
- Internal Developer Platform
- Platform Engineering
---
