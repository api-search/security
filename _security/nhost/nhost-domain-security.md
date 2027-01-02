---
api_specs:
- filename: nhost-authentication-api-openapi.yml
  format: yaml
  label: Nhost Authentication API
  slug: nhost-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-authentication-api-openapi.yml
- filename: nhost-documentation-api-openapi.yml
  format: yaml
  label: Nhost Documentation API
  slug: nhost-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-documentation-api-openapi.yml
- filename: nhost-excludeme-api-openapi.yml
  format: yaml
  label: Nhost Excludeme API
  slug: nhost-excludeme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-excludeme-api-openapi.yml
- filename: nhost-files-api-openapi.yml
  format: yaml
  label: Nhost Files API
  slug: nhost-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-files-api-openapi.yml
- filename: nhost-operations-api-openapi.yml
  format: yaml
  label: Nhost Operations API
  slug: nhost-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-operations-api-openapi.yml
- filename: nhost-security-api-openapi.yml
  format: yaml
  label: Nhost Security API
  slug: nhost-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-security-api-openapi.yml
- filename: nhost-session-api-openapi.yml
  format: yaml
  label: Nhost Session API
  slug: nhost-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-session-api-openapi.yml
- filename: nhost-storage-api-openapi.yml
  format: yaml
  label: Nhost Storage API
  slug: nhost-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-storage-api-openapi.yml
- filename: nhost-system-api-openapi.yml
  format: yaml
  label: Nhost System API
  slug: nhost-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-system-api-openapi.yml
- filename: nhost-user-api-openapi.yml
  format: yaml
  label: Nhost User API
  slug: nhost-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-user-api-openapi.yml
- filename: nhost-verification-api-openapi.yml
  format: yaml
  label: Nhost Verification API
  slug: nhost-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhost/openapi/nhost-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nhost.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 14 15:37:40 2027 GMT
  host: nhost.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 20 12:36:49 2026 GMT
  host: docs.nhost.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nhost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nhost, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nhost
provider_slug: nhost
slug: nhost-domain-security
source_filename: nhost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nhost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:37:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.nhost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 20 12:36:49 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nhost.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nhost/security/nhost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GraphQL
- PostgreSQL
- Authentication
- File Storage
- Serverless Functions
- Real-Time
- Open Source
- Firebase Alternative
- Backend-as-a-Service
- Passwordless
---
