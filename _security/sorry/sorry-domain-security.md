---
api_specs:
- filename: sorry-components-api-openapi.yml
  format: yaml
  label: Sorry Components API
  slug: sorry-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorry/openapi/sorry-components-api-openapi.yml
- filename: sorry-notice-updates-api-openapi.yml
  format: yaml
  label: Sorry Notice Updates API
  slug: sorry-notice-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorry/openapi/sorry-notice-updates-api-openapi.yml
- filename: sorry-notices-api-openapi.yml
  format: yaml
  label: Sorry Notices API
  slug: sorry-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorry/openapi/sorry-notices-api-openapi.yml
- filename: sorry-status-pages-api-openapi.yml
  format: yaml
  label: Sorry Status Pages API
  slug: sorry-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorry/openapi/sorry-status-pages-api-openapi.yml
- filename: sorry-subscribers-api-openapi.yml
  format: yaml
  label: Sorry Subscribers API
  slug: sorry-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorry/openapi/sorry-subscribers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:webservices+caa@sorryapp.com"
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sorryapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - postman
hosts:
- cert_expires: Feb  8 03:33:49 2027 GMT
  host: www.sorryapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 16 21:15:51 2027 GMT
  host: docs.sorryapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 16:03:33 2027 GMT
  host: api.sorryapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sorry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sorry, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sorry
provider_slug: sorry
slug: sorry-domain-security
source_filename: sorry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sorryapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:33:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sorryapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 21:15:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sorryapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:03:33 2027 GMT\n  hsts: null\ndomains:\n- domain: sorryapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:webservices+caa@sorryapp.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sorry/security/sorry-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Status Pages
- Incident Management
- Developer Tools
- Monitoring
- Notification
---
