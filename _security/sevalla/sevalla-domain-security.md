---
api_specs:
- filename: sevalla-applications-api-openapi.yml
  format: yaml
  label: Sevalla Applications API
  slug: sevalla-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevalla/openapi/sevalla-applications-api-openapi.yml
- filename: sevalla-company-api-openapi.yml
  format: yaml
  label: Sevalla Company API
  slug: sevalla-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevalla/openapi/sevalla-company-api-openapi.yml
- filename: sevalla-databases-api-openapi.yml
  format: yaml
  label: Sevalla Databases API
  slug: sevalla-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevalla/openapi/sevalla-databases-api-openapi.yml
- filename: sevalla-deployments-api-openapi.yml
  format: yaml
  label: Sevalla Deployments API
  slug: sevalla-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevalla/openapi/sevalla-deployments-api-openapi.yml
- filename: sevalla-object-storage-api-openapi.yml
  format: yaml
  label: Sevalla Object Storage API
  slug: sevalla-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevalla/openapi/sevalla-object-storage-api-openapi.yml
- filename: sevalla-pipelines-api-openapi.yml
  format: yaml
  label: Sevalla Pipelines API
  slug: sevalla-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevalla/openapi/sevalla-pipelines-api-openapi.yml
- filename: sevalla-static-sites-api-openapi.yml
  format: yaml
  label: Sevalla Static Sites API
  slug: sevalla-static-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sevalla/openapi/sevalla-static-sites-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sevalla.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - stripe
hosts:
- cert_expires: Jan 30 01:30:55 2027 GMT
  host: sevalla.com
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
- cert_expires: Feb 23 09:41:05 2027 GMT
  host: api-docs.sevalla.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 14:15:35 2027 GMT
  host: api.sevalla.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sevalla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sevalla, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sevalla
provider_slug: sevalla
slug: sevalla-domain-security
source_filename: sevalla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sevalla.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:30:55 2027 GMT\n  hsts: false\n- host: api-docs.sevalla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:41:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sevalla.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 14:15:35 2027 GMT\n  hsts: null\ndomains:\n- domain: sevalla.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sevalla/security/sevalla-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hosting
- Platform-as-a-Service
- Cloud
- Deployment
- Database
- Static Sites
- Object Storage
---
