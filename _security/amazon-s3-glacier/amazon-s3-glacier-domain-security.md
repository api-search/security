---
api_specs:
- filename: amazon-s3-glacier-vaults-api-openapi.yml
  format: yaml
  label: Amazon S3 Glacier Vaults API
  slug: amazon-s3-glacier-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-s3-glacier/openapi/amazon-s3-glacier-vaults-api-openapi.yml
- filename: amazon-s3-glacier-access-policy-api-openapi.yml
  format: yaml
  label: Amazon S3 Glacier S3 Glacier Access Policy API
  slug: amazon-s3-glacier-access-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-s3-glacier/openapi/amazon-s3-glacier-access-policy-api-openapi.yml
- filename: amazon-s3-glacier-lock-policy-api-openapi.yml
  format: yaml
  label: Amazon S3 Glacier S3 Glacier Lock Policy API
  slug: amazon-s3-glacier-lock-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-s3-glacier/openapi/amazon-s3-glacier-lock-policy-api-openapi.yml
- filename: amazon-s3-glacier-multipart-uploads-api-openapi.yml
  format: yaml
  label: Amazon S3 Glacier S3 Glacier Multipart Uploads API
  slug: amazon-s3-glacier-multipart-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-s3-glacier/openapi/amazon-s3-glacier-multipart-uploads-api-openapi.yml
- filename: amazon-s3-glacier-notification-configuration-api-openapi.yml
  format: yaml
  label: Amazon S3 Glacier S3 Glacier Notification Configuration API
  slug: amazon-s3-glacier-notification-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-s3-glacier/openapi/amazon-s3-glacier-notification-configuration-api-openapi.yml
- filename: amazon-s3-glacier-operations-api-openapi.yml
  format: yaml
  label: Amazon S3 Glacier S3 Glacier Operations API
  slug: amazon-s3-glacier-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-s3-glacier/openapi/amazon-s3-glacier-operations-api-openapi.yml
- filename: amazon-s3-glacier-tags-api-openapi.yml
  format: yaml
  label: Amazon S3 Glacier S3 Glacier Tags API
  slug: amazon-s3-glacier-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-s3-glacier/openapi/amazon-s3-glacier-tags-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: console.aws.amazon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: glacier.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amazon S3 Glacier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon S3 Glacier, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon S3 Glacier
provider_slug: amazon-s3-glacier
slug: amazon-s3-glacier-domain-security
source_filename: amazon-s3-glacier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: console.aws.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: null\n- host: glacier.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-s3-glacier/security/amazon-s3-glacier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Archives
- Amazon Web Services
- Backup
- Storage
---
