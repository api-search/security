---
api_specs:
- filename: lakpura-com-authentication-api-openapi.yml
  format: yaml
  label: Lakpura Authentication API
  slug: lakpura-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakpura-com/openapi/lakpura-com-authentication-api-openapi.yml
- filename: lakpura-com-customers-api-openapi.yml
  format: yaml
  label: Lakpura Customers API
  slug: lakpura-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakpura-com/openapi/lakpura-com-customers-api-openapi.yml
- filename: lakpura-com-jobs-api-openapi.yml
  format: yaml
  label: Lakpura Jobs API
  slug: lakpura-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakpura-com/openapi/lakpura-com-jobs-api-openapi.yml
- filename: lakpura-com-notifications-api-openapi.yml
  format: yaml
  label: Lakpura Notifications API
  slug: lakpura-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakpura-com/openapi/lakpura-com-notifications-api-openapi.yml
- filename: lakpura-com-users-api-openapi.yml
  format: yaml
  label: Lakpura Users API
  slug: lakpura-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakpura-com/openapi/lakpura-com-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: lakpura.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - apple
  - microsoft
hosts:
- cert_expires: Feb  1 19:46:53 2027 GMT
  host: lakpura.com
  hsts: true
  hsts_max_age: 7889238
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
- cert_expires: Feb 27 07:23:51 2027 GMT
  host: api.lakpura.com
  hsts: false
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
- cert_expires: Mar  9 05:35:35 2027 GMT
  host: app.lakpura.com
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lakpura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lakpura, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Lakpura
provider_slug: lakpura-com
slug: lakpura-com-domain-security
source_filename: lakpura-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lakpura.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:46:53 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: api.lakpura.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:23:51 2027 GMT\n  hsts: false\n- host: app.lakpura.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:35:35 2027 GMT\n  hsts: false\ndomains:\n- domain: lakpura.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n\
  \  - apple\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lakpura-com/security/lakpura-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel
- E-Commerce
- IT Services
- Sri Lanka
- Marketplace
---
