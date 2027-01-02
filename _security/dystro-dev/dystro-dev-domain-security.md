---
api_specs:
- filename: dystro-dev-accounts-api-openapi.yml
  format: yaml
  label: dystro-dev Accounts API
  slug: dystro-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-accounts-api-openapi.yml
- filename: dystro-dev-analytics-api-openapi.yml
  format: yaml
  label: dystro-dev Analytics API
  slug: dystro-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-analytics-api-openapi.yml
- filename: dystro-dev-api-keys-api-openapi.yml
  format: yaml
  label: dystro-dev API Keys API
  slug: dystro-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-api-keys-api-openapi.yml
- filename: dystro-dev-campaigns-api-openapi.yml
  format: yaml
  label: dystro-dev Campaigns API
  slug: dystro-dev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-campaigns-api-openapi.yml
- filename: dystro-dev-connect-api-openapi.yml
  format: yaml
  label: dystro-dev Connect API
  slug: dystro-dev-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-connect-api-openapi.yml
- filename: dystro-dev-inbox-api-openapi.yml
  format: yaml
  label: dystro-dev Inbox API
  slug: dystro-dev-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-inbox-api-openapi.yml
- filename: dystro-dev-media-api-openapi.yml
  format: yaml
  label: dystro-dev Media API
  slug: dystro-dev-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-media-api-openapi.yml
- filename: dystro-dev-meta-api-openapi.yml
  format: yaml
  label: dystro-dev Meta API
  slug: dystro-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-meta-api-openapi.yml
- filename: dystro-dev-posts-api-openapi.yml
  format: yaml
  label: dystro-dev Posts API
  slug: dystro-dev-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-posts-api-openapi.yml
- filename: dystro-dev-queue-api-openapi.yml
  format: yaml
  label: dystro-dev Queue API
  slug: dystro-dev-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-queue-api-openapi.yml
- filename: dystro-dev-webhooks-api-openapi.yml
  format: yaml
  label: dystro-dev Webhooks API
  slug: dystro-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dystro-dev/openapi/dystro-dev-webhooks-api-openapi.yml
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
  domain: dystro.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: convex.site
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 13:59:28 2027 GMT
  host: dystro.dev
  hsts: null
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
- cert_expires: Feb 18 12:07:03 2027 GMT
  host: app.dystro.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 10:01:47 2027 GMT
  host: lovable-anaconda-804.convex.site
  hsts: null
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
name: dystro-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dystro-dev, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: dystro-dev
provider_slug: dystro-dev
slug: dystro-dev-domain-security
source_filename: dystro-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dystro.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 13:59:28 2027 GMT\n  hsts: null\n- host: app.dystro.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 12:07:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: lovable-anaconda-804.convex.site\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:01:47 2027 GMT\n  hsts: null\ndomains:\n- domain: dystro.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: convex.site\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dystro-dev/security/dystro-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Developers
- Technology
- Integration
---
