---
api_specs:
- filename: ckan-action-api-openapi.yml
  format: yaml
  label: CKAN Action API
  slug: ckan-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ckan/openapi/ckan-action-api-openapi.yml
- filename: ckan-ckan-api-api-openapi.yml
  format: yaml
  label: CKAN CKAN API
  slug: ckan-ckan-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ckan/openapi/ckan-ckan-api-api-openapi.yml
- filename: ckan-search-api-openapi.yml
  format: yaml
  label: CKAN Search API
  slug: ckan-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ckan/openapi/ckan-search-api-openapi.yml
- filename: ckan-solr-api-openapi.yml
  format: yaml
  label: CKAN Solr API
  slug: ckan-solr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ckan/openapi/ckan-solr-api-openapi.yml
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
  domain: ckan.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 11 23:59:59 2027 GMT
  host: ckan.org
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
- cert_expires: Jan 28 11:23:32 2027 GMT
  host: docs.ckan.org
  hsts: false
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
- cert_expires: Mar  1 09:23:45 2027 GMT
  host: demo.ckan.org
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CKAN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CKAN, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CKAN
provider_slug: ckan
slug: ckan-domain-security
source_filename: ckan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ckan.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: false\n- host: docs.ckan.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:23:32 2027 GMT\n  hsts: false\n- host: demo.ckan.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 09:23:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ckan.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ckan/security/ckan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Open Source
- Data Management
- Government
- Community
---
