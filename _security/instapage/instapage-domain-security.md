---
api_specs:
- filename: instapage-workspaces-api-openapi.yml
  format: yaml
  label: Instapage Workspaces API
  slug: instapage-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-workspaces-api-openapi.yml
- filename: instapage-analytics-api-openapi.yml
  format: yaml
  label: Instapage Analytics API
  slug: instapage-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-analytics-api-openapi.yml
- filename: instapage-assets-api-openapi.yml
  format: yaml
  label: Instapage Assets API
  slug: instapage-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-assets-api-openapi.yml
- filename: instapage-collections-api-openapi.yml
  format: yaml
  label: Instapage Collections API
  slug: instapage-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-collections-api-openapi.yml
- filename: instapage-domains-api-openapi.yml
  format: yaml
  label: Instapage Domains API
  slug: instapage-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-domains-api-openapi.yml
- filename: instapage-experiments-api-openapi.yml
  format: yaml
  label: Instapage Experiments API
  slug: instapage-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-experiments-api-openapi.yml
- filename: instapage-form-submissions-api-openapi.yml
  format: yaml
  label: Instapage Form Submissions API
  slug: instapage-form-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-form-submissions-api-openapi.yml
- filename: instapage-groups-api-openapi.yml
  format: yaml
  label: Instapage Groups API
  slug: instapage-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-groups-api-openapi.yml
- filename: instapage-pages-api-openapi.yml
  format: yaml
  label: Instapage Pages API
  slug: instapage-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-pages-api-openapi.yml
- filename: instapage-personalizations-api-openapi.yml
  format: yaml
  label: Instapage Personalizations API
  slug: instapage-personalizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-personalizations-api-openapi.yml
- filename: instapage-team-members-api-openapi.yml
  format: yaml
  label: Instapage Team Members API
  slug: instapage-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapage/openapi/instapage-team-members-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: instapage.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - miro
hosts:
- cert_expires: Feb 12 12:15:36 2027 GMT
  host: instapage.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 08:56:28 2027 GMT
  host: devdocs.instapage.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 08:56:28 2027 GMT
  host: api.instapage.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Instapage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instapage, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Instapage
provider_slug: instapage
slug: instapage-domain-security
source_filename: instapage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instapage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:15:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: devdocs.instapage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 08:56:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.instapage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 08:56:28 2027 GMT\n  hsts: null\ndomains:\n- domain: instapage.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog;\
  \ cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instapage/security/instapage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Landing Pages
- Conversion Optimization
- Marketing
- A/B Testing
- Post-Click Optimization
- Lead Generation
---
