---
api_specs:
- filename: roadie-io-catalog-api-openapi.yml
  format: yaml
  label: Roadie Catalog API
  slug: roadie-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadie-io/openapi/roadie-io-catalog-api-openapi.yml
- filename: roadie-io-entity-push-api-openapi.yml
  format: yaml
  label: Roadie Entity Push API
  slug: roadie-io-entity-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadie-io/openapi/roadie-io-entity-push-api-openapi.yml
- filename: roadie-io-scaffolder-api-openapi.yml
  format: yaml
  label: Roadie Scaffolder API
  slug: roadie-io-scaffolder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadie-io/openapi/roadie-io-scaffolder-api-openapi.yml
- filename: roadie-io-tech-insights-api-openapi.yml
  format: yaml
  label: Roadie Tech Insights API
  slug: roadie-io-tech-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadie-io/openapi/roadie-io-tech-insights-api-openapi.yml
- filename: roadie-io-techdocs-api-openapi.yml
  format: yaml
  label: Roadie TechDocs API
  slug: roadie-io-techdocs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadie-io/openapi/roadie-io-techdocs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: roadie.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: roadie.so
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 17:56:10 2027 GMT
  host: roadie.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 05:03:06 2027 GMT
  host: api.roadie.so
  hsts: null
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
name: Roadie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roadie, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Roadie
provider_slug: roadie-io
slug: roadie-io-domain-security
source_filename: roadie-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roadie.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:56:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.roadie.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 05:03:06 2027 GMT\n  hsts: null\ndomains:\n- domain: roadie.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: roadie.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roadie-io/security/roadie-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Software Catalog
- Internal Developer Portal
- Backstage
- Developer Experience
- Developer Portal
- Managed Backstage
- Scaffolder
- Tech Docs
- Service Catalog
- Platform Engineering
- Developer Tools
---
