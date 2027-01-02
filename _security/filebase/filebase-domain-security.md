---
api_specs:
- filename: filebase-buckets-api-openapi.yml
  format: yaml
  label: Filebase Buckets API
  slug: filebase-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-buckets-api-openapi.yml
- filename: filebase-data-management-api-openapi.yml
  format: yaml
  label: Filebase Data Management API
  slug: filebase-data-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-data-management-api-openapi.yml
- filename: filebase-ipns-api-openapi.yml
  format: yaml
  label: Filebase IPNS API
  slug: filebase-ipns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-ipns-api-openapi.yml
- filename: filebase-keypairs-api-openapi.yml
  format: yaml
  label: Filebase Keypairs API
  slug: filebase-keypairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-keypairs-api-openapi.yml
- filename: filebase-mfs-api-openapi.yml
  format: yaml
  label: Filebase MFS API
  slug: filebase-mfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-mfs-api-openapi.yml
- filename: filebase-multipart-upload-api-openapi.yml
  format: yaml
  label: Filebase Multipart Upload API
  slug: filebase-multipart-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-multipart-upload-api-openapi.yml
- filename: filebase-node-api-openapi.yml
  format: yaml
  label: Filebase Node API
  slug: filebase-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-node-api-openapi.yml
- filename: filebase-objects-api-openapi.yml
  format: yaml
  label: Filebase Objects API
  slug: filebase-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-objects-api-openapi.yml
- filename: filebase-pinning-api-openapi.yml
  format: yaml
  label: Filebase Pinning API
  slug: filebase-pinning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-pinning-api-openapi.yml
- filename: filebase-pins-api-openapi.yml
  format: yaml
  label: Filebase Pins API
  slug: filebase-pins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-pins-api-openapi.yml
- filename: filebase-usage-api-openapi.yml
  format: yaml
  label: Filebase Usage API
  slug: filebase-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filebase/openapi/filebase-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: filebase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: filebase.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 17:25:26 2027 GMT
  host: filebase.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 15:34:49 2027 GMT
  host: s3.filebase.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 18:18:26 2027 GMT
  host: api.filebase.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Filebase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Filebase, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Filebase
provider_slug: filebase
slug: filebase-domain-security
source_filename: filebase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: filebase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:25:26 2027 GMT\n  hsts: false\n- host: s3.filebase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:34:49 2027 GMT\n  hsts: null\n- host: api.filebase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:18:26 2027 GMT\n  hsts: null\ndomains:\n- domain: filebase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: filebase.io\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/filebase/security/filebase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Object Storage
- IPFS
- S3 Compatible
- Decentralized Storage
- Pinning
- Web3
- Cloud Storage
- Blockchain
- Storage
---
