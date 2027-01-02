---
api_specs:
- filename: cloudflare-r2-buckets-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Buckets API
  slug: cloudflare-r2-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-buckets-api-openapi.yml
- filename: cloudflare-r2-cors-api-openapi.yml
  format: yaml
  label: Cloudflare R2 CORS API
  slug: cloudflare-r2-cors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-cors-api-openapi.yml
- filename: cloudflare-r2-credential-management-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Credential Management API
  slug: cloudflare-r2-credential-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-credential-management-api-openapi.yml
- filename: cloudflare-r2-lifecycle-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Lifecycle API
  slug: cloudflare-r2-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-lifecycle-api-openapi.yml
- filename: cloudflare-r2-maintenance-configuration-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Maintenance Configuration API
  slug: cloudflare-r2-maintenance-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-maintenance-configuration-api-openapi.yml
- filename: cloudflare-r2-multipart-upload-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Multipart Upload API
  slug: cloudflare-r2-multipart-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-multipart-upload-api-openapi.yml
- filename: cloudflare-r2-namespace-management-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Namespace Management API
  slug: cloudflare-r2-namespace-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-namespace-management-api-openapi.yml
- filename: cloudflare-r2-objects-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Objects API
  slug: cloudflare-r2-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-objects-api-openapi.yml
- filename: cloudflare-r2-r2-account-api-openapi.yml
  format: yaml
  label: Cloudflare R2 R2 Account API
  slug: cloudflare-r2-r2-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-r2-account-api-openapi.yml
- filename: cloudflare-r2-r2-bucket-api-openapi.yml
  format: yaml
  label: Cloudflare R2 R2 Bucket API
  slug: cloudflare-r2-r2-bucket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-r2-bucket-api-openapi.yml
- filename: cloudflare-r2-r2-catalog-management-api-openapi.yml
  format: yaml
  label: Cloudflare R2 R2 Catalog Management API
  slug: cloudflare-r2-r2-catalog-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-r2-catalog-management-api-openapi.yml
- filename: cloudflare-r2-r2-object-api-openapi.yml
  format: yaml
  label: Cloudflare R2 R2 Object API
  slug: cloudflare-r2-r2-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-r2-object-api-openapi.yml
- filename: cloudflare-r2-table-maintenance-configuration-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Table Maintenance Configuration API
  slug: cloudflare-r2-table-maintenance-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-table-maintenance-configuration-api-openapi.yml
- filename: cloudflare-r2-table-management-api-openapi.yml
  format: yaml
  label: Cloudflare R2 Table Management API
  slug: cloudflare-r2-table-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudflare-r2/openapi/cloudflare-r2-table-management-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cloudflare.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cloudflarestorage.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 10:17:38 2027 GMT
  host: www.cloudflare.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  8 20:58:33 2027 GMT
  host: developers.cloudflare.com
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
- host: <account_id>.r2.cloudflarestorage.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cloudflare R2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudflare R2, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cloudflare R2
provider_slug: cloudflare-r2
slug: cloudflare-r2-domain-security
source_filename: cloudflare-r2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudflare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:17:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.cloudflare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:58:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: <account_id>.r2.cloudflarestorage.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cloudflare.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"\
  ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudflarestorage.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudflare-r2/security/cloudflare-r2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Object Storage
- Cloud Storage
- S3 Compatible
- Egress-Free
- Buckets
- Developer Platform
- Cloudflare
- Storage
---
