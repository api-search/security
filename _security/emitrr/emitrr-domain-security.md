---
api_specs:
- filename: emitrr-actions-api-openapi.yml
  format: yaml
  label: Emitrr Actions API
  slug: emitrr-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitrr/openapi/emitrr-actions-api-openapi.yml
- filename: emitrr-branches-api-openapi.yml
  format: yaml
  label: Emitrr Branches API
  slug: emitrr-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitrr/openapi/emitrr-branches-api-openapi.yml
- filename: emitrr-core-api-openapi.yml
  format: yaml
  label: Emitrr Core API
  slug: emitrr-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitrr/openapi/emitrr-core-api-openapi.yml
- filename: emitrr-filters-api-openapi.yml
  format: yaml
  label: Emitrr Filters API
  slug: emitrr-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitrr/openapi/emitrr-filters-api-openapi.yml
- filename: emitrr-health-api-openapi.yml
  format: yaml
  label: Emitrr Health API
  slug: emitrr-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitrr/openapi/emitrr-health-api-openapi.yml
- filename: emitrr-triggers-api-openapi.yml
  format: yaml
  label: Emitrr Triggers API
  slug: emitrr-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitrr/openapi/emitrr-triggers-api-openapi.yml
- filename: emitrr-workflows-api-openapi.yml
  format: yaml
  label: Emitrr Workflows API
  slug: emitrr-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitrr/openapi/emitrr-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emitrr.com
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Feb 25 00:02:28 2027 GMT
  host: emitrr.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  6 01:37:17 2027 GMT
  host: dev-workflows-manager.emitrr.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Emitrr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emitrr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Emitrr
provider_slug: emitrr
slug: emitrr-domain-security
source_filename: emitrr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emitrr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 25 00:02:28 2027 GMT\n  hsts: false\n- host: dev-workflows-manager.emitrr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 01:37:17 2027 GMT\n  hsts: false\ndomains:\n- domain: emitrr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emitrr/security/emitrr-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Healthcare
- Artificial Intelligence
- Communications
- Messaging
- Software-as-a-Service
---
