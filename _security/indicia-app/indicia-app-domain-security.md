---
api_specs:
- filename: indicia-app-activity-api-openapi.yml
  format: yaml
  label: Indicia Activity API
  slug: indicia-app-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-activity-api-openapi.yml
- filename: indicia-app-infrastructure-api-openapi.yml
  format: yaml
  label: Indicia Infrastructure API
  slug: indicia-app-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-infrastructure-api-openapi.yml
- filename: indicia-app-intelligence-api-openapi.yml
  format: yaml
  label: Indicia Intelligence API
  slug: indicia-app-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-intelligence-api-openapi.yml
- filename: indicia-app-organizations-api-openapi.yml
  format: yaml
  label: Indicia Organizations API
  slug: indicia-app-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-organizations-api-openapi.yml
- filename: indicia-app-pricing-api-openapi.yml
  format: yaml
  label: Indicia Pricing API
  slug: indicia-app-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-pricing-api-openapi.yml
- filename: indicia-app-socials-api-openapi.yml
  format: yaml
  label: Indicia Socials API
  slug: indicia-app-socials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-socials-api-openapi.yml
- filename: indicia-app-tools-api-openapi.yml
  format: yaml
  label: Indicia Tools API
  slug: indicia-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-tools-api-openapi.yml
- filename: indicia-app-unified-api-openapi.yml
  format: yaml
  label: Indicia Unified API
  slug: indicia-app-unified-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-unified-api-openapi.yml
- filename: indicia-app-users-api-openapi.yml
  format: yaml
  label: Indicia Users API
  slug: indicia-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indicia-app/openapi/indicia-app-users-api-openapi.yml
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
  dnssec_validated: true
  domain: indicia.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 12 23:52:01 2027 GMT
  host: indicia.app
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar  7 07:14:34 2027 GMT
  host: api.indicia.app
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Indicia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indicia, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Indicia
provider_slug: indicia-app
slug: indicia-app-domain-security
source_filename: indicia-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: indicia.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:52:01 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.indicia.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:14:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: indicia.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indicia-app/security/indicia-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- OSINT
- Investigations
- Data Aggregation
- Cybersecurity
- Open Source
---
