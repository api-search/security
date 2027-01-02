---
api_specs:
- filename: jetic-api-specifications-api-openapi.yml
  format: yaml
  label: Jetic API Specifications API
  slug: jetic-api-specifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetic/openapi/jetic-api-specifications-api-openapi.yml
- filename: jetic-clusters-api-openapi.yml
  format: yaml
  label: Jetic Clusters API
  slug: jetic-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetic/openapi/jetic-clusters-api-openapi.yml
- filename: jetic-deployments-api-openapi.yml
  format: yaml
  label: Jetic Deployments API
  slug: jetic-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetic/openapi/jetic-deployments-api-openapi.yml
- filename: jetic-integrations-api-openapi.yml
  format: yaml
  label: Jetic Integrations API
  slug: jetic-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetic/openapi/jetic-integrations-api-openapi.yml
- filename: jetic-monitoring-api-openapi.yml
  format: yaml
  label: Jetic Monitoring API
  slug: jetic-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetic/openapi/jetic-monitoring-api-openapi.yml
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
  domain: jetic.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 20:23:47 2027 GMT
  host: jetic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 11:13:43 2027 GMT
  host: docs.jetic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 07:07:37 2027 GMT
  host: app.us1.jetic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jetic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jetic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jetic
provider_slug: jetic
slug: jetic-domain-security
source_filename: jetic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jetic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:23:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.jetic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:13:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.us1.jetic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 07:07:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jetic.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jetic/security/jetic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache Camel
- Integration
- iPaaS
- Pro-Code-API-Composition
---
