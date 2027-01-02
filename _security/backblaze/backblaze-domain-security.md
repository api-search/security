---
api_specs:
- filename: backblaze-application-keys-api-openapi.yml
  format: yaml
  label: Backblaze Application Keys API
  slug: backblaze-application-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backblaze/openapi/backblaze-application-keys-api-openapi.yml
- filename: backblaze-authorization-api-openapi.yml
  format: yaml
  label: Backblaze Authorization API
  slug: backblaze-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backblaze/openapi/backblaze-authorization-api-openapi.yml
- filename: backblaze-buckets-api-openapi.yml
  format: yaml
  label: Backblaze Buckets API
  slug: backblaze-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backblaze/openapi/backblaze-buckets-api-openapi.yml
- filename: backblaze-files-api-openapi.yml
  format: yaml
  label: Backblaze Files API
  slug: backblaze-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backblaze/openapi/backblaze-files-api-openapi.yml
- filename: backblaze-large-files-api-openapi.yml
  format: yaml
  label: Backblaze Large Files API
  slug: backblaze-large-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backblaze/openapi/backblaze-large-files-api-openapi.yml
- filename: backblaze-notifications-api-openapi.yml
  format: yaml
  label: Backblaze Notifications API
  slug: backblaze-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backblaze/openapi/backblaze-notifications-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: backblaze.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - openai
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: backblazeb2.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb  2 21:58:06 2027 GMT
  host: www.backblaze.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb 16 21:10:51 2027 GMT
  host: api.backblazeb2.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Backblaze Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Backblaze, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Backblaze
provider_slug: backblaze
slug: backblaze-domain-security
source_filename: backblaze-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.backblaze.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:58:06 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.backblazeb2.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 21:10:51 2027 GMT\n  hsts: null\ndomains:\n- domain: backblaze.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: backblazeb2.com\n  dnssec:\
  \ true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/backblaze/security/backblaze-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud Storage
- Object Storage
- Storage
- Backup
- Artificial Intelligence
- S3 Compatible
- Media
- Enterprise
---
