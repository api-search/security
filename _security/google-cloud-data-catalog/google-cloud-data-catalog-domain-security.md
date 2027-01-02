---
api_specs:
- filename: google-cloud-data-catalog-catalog-api-openapi.yml
  format: yaml
  label: Google Cloud Data Catalog Catalog API
  slug: google-cloud-data-catalog-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-data-catalog/openapi/google-cloud-data-catalog-catalog-api-openapi.yml
- filename: google-cloud-data-catalog-folders-api-openapi.yml
  format: yaml
  label: Google Cloud Data Catalog Folders API
  slug: google-cloud-data-catalog-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-data-catalog/openapi/google-cloud-data-catalog-folders-api-openapi.yml
- filename: google-cloud-data-catalog-organizations-api-openapi.yml
  format: yaml
  label: Google Cloud Data Catalog Organizations API
  slug: google-cloud-data-catalog-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-data-catalog/openapi/google-cloud-data-catalog-organizations-api-openapi.yml
- filename: google-cloud-data-catalog-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Data Catalog Projects API
  slug: google-cloud-data-catalog-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-data-catalog/openapi/google-cloud-data-catalog-projects-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 08:37:03 2027 GMT
  host: www.google.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: cloud.google.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:35:58 2027 GMT
  host: docs.cloud.google.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Cloud Data Catalog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Cloud Data Catalog, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Cloud Data Catalog
provider_slug: google-cloud-data-catalog
slug: google-cloud-data-catalog-domain-security
source_filename: google-cloud-data-catalog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.google.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:37:03 2027 GMT\n  hsts: false\n- host: cloud.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cloud.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:35:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-data-catalog/security/google-cloud-data-catalog-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Catalog
- Data Governance
- Google Cloud
- Metadata
---
