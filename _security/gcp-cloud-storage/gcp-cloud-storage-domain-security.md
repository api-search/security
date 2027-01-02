---
api_specs:
- filename: gcp-cloud-storage-anywherecaches-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Anywhere Caches API
  slug: gcp-cloud-storage-anywherecaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-anywherecaches-api-openapi.yml
- filename: gcp-cloud-storage-folders-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Folders API
  slug: gcp-cloud-storage-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-folders-api-openapi.yml
- filename: gcp-cloud-storage-managedfolders-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Managed Folders API
  slug: gcp-cloud-storage-managedfolders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-managedfolders-api-openapi.yml
- filename: gcp-cloud-storage-notifications-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Notifications API
  slug: gcp-cloud-storage-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-notifications-api-openapi.yml
- filename: gcp-cloud-storage-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Operations API
  slug: gcp-cloud-storage-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-operations-api-openapi.yml
- filename: gcp-cloud-storage-rapidcaches-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Rapid Caches API
  slug: gcp-cloud-storage-rapidcaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-rapidcaches-api-openapi.yml
- filename: gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Bucket Access Controls API
  slug: gcp-cloud-storage-bucketaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-buckets-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Buckets API
  slug: gcp-cloud-storage-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-buckets-api-openapi.yml
- filename: gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Default Object Access Controls API
  slug: gcp-cloud-storage-defaultobjectaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-objectaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Object Access Controls API
  slug: gcp-cloud-storage-objectaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-objectaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-objects-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Objects API
  slug: gcp-cloud-storage-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-objects-api-openapi.yml
- filename: gcp-cloud-storage-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Projects API
  slug: gcp-cloud-storage-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-projects-api-openapi.yml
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
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: googleapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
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
- cert_expires: Feb 22 08:39:40 2027 GMT
  host: storage.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Cloud Storage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Cloud Storage, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Cloud Storage
provider_slug: gcp-cloud-storage
slug: gcp-cloud-storage-domain-security
source_filename: gcp-cloud-storage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.google.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:37:03 2027 GMT\n  hsts: false\n- host: cloud.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: storage.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:39:40 2027 GMT\n  hsts: null\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n\
  \  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: googleapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gcp-cloud-storage/security/gcp-cloud-storage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Archival
- Backup
- Blob Storage
- Cloud Storage
- Data
- File Storage
- Google Cloud
- Object Storage
- Storage
---
