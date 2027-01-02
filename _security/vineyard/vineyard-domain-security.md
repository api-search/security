---
api_specs:
- filename: vineyard-blobs-api-openapi.yml
  format: yaml
  label: Vineyard Blobs API
  slug: vineyard-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vineyard/openapi/vineyard-blobs-api-openapi.yml
- filename: vineyard-connection-api-openapi.yml
  format: yaml
  label: Vineyard Connection API
  slug: vineyard-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vineyard/openapi/vineyard-connection-api-openapi.yml
- filename: vineyard-metadata-api-openapi.yml
  format: yaml
  label: Vineyard Metadata API
  slug: vineyard-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vineyard/openapi/vineyard-metadata-api-openapi.yml
- filename: vineyard-names-api-openapi.yml
  format: yaml
  label: Vineyard Names API
  slug: vineyard-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vineyard/openapi/vineyard-names-api-openapi.yml
- filename: vineyard-objects-api-openapi.yml
  format: yaml
  label: Vineyard Objects API
  slug: vineyard-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vineyard/openapi/vineyard-objects-api-openapi.yml
- filename: vineyard-persistence-api-openapi.yml
  format: yaml
  label: Vineyard Persistence API
  slug: vineyard-persistence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vineyard/openapi/vineyard-persistence-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: v6d.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 21:09:49 2027 GMT
  host: v6d.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vineyard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vineyard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Vineyard
provider_slug: vineyard
slug: vineyard-domain-security
source_filename: vineyard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: v6d.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:09:49 2027 GMT\n  hsts: false\ndomains:\n- domain: v6d.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vineyard/security/vineyard-domain-security.yml
summary_line: TLSv1.3
tags:
- Big Data
- CNCF
- Cloud-Native
- Data Engineering
- Distributed Systems
- In-Memory Storage
- Kubernetes
- Machine Learning
- Metadata Management
- Python
- Zero-Copy
---
