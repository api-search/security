---
api_specs:
- filename: redditapis-com-account-api-openapi.yml
  format: yaml
  label: redditapis-com Account API
  slug: redditapis-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-account-api-openapi.yml
- filename: redditapis-com-auth-api-openapi.yml
  format: yaml
  label: redditapis-com Auth API
  slug: redditapis-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-auth-api-openapi.yml
- filename: redditapis-com-direct-messages-api-openapi.yml
  format: yaml
  label: redditapis-com Direct Messages API
  slug: redditapis-com-direct-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-direct-messages-api-openapi.yml
- filename: redditapis-com-feedback-api-openapi.yml
  format: yaml
  label: redditapis-com Feedback API
  slug: redditapis-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-feedback-api-openapi.yml
- filename: redditapis-com-listings-search-api-openapi.yml
  format: yaml
  label: redditapis-com Listings & Search API
  slug: redditapis-com-listings-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-listings-search-api-openapi.yml
- filename: redditapis-com-monitoring-api-openapi.yml
  format: yaml
  label: redditapis-com Monitoring API
  slug: redditapis-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-monitoring-api-openapi.yml
- filename: redditapis-com-posts-api-openapi.yml
  format: yaml
  label: redditapis-com Posts API
  slug: redditapis-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-posts-api-openapi.yml
- filename: redditapis-com-profile-api-openapi.yml
  format: yaml
  label: redditapis-com Profile API
  slug: redditapis-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-profile-api-openapi.yml
- filename: redditapis-com-users-api-openapi.yml
  format: yaml
  label: redditapis-com Users API
  slug: redditapis-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-users-api-openapi.yml
- filename: redditapis-com-write-api-openapi.yml
  format: yaml
  label: redditapis-com Write API
  slug: redditapis-com-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-write-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:emma@redditapis.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: redditapis.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 07:19:00 2027 GMT
  host: redditapis.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 14:10:24 2027 GMT
  host: www.redditapis.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 10:55:01 2027 GMT
  host: api.redditapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: redditapis-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for redditapis-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: redditapis-com
provider_slug: redditapis-com
slug: redditapis-com-domain-security
source_filename: redditapis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: redditapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:19:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.redditapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:10:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.redditapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:55:01 2027 GMT\n  hsts: null\ndomains:\n- domain: redditapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:emma@redditapis.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/redditapis-com/security/redditapis-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Reddit
- Pay-per-call
- Artificial Intelligence
---
