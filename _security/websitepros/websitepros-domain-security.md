---
api_specs:
- filename: websitepros-domains-api-openapi.yml
  format: yaml
  label: WebsitePros Domains API
  slug: websitepros-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websitepros/openapi/websitepros-domains-api-openapi.yml
- filename: websitepros-health-api-openapi.yml
  format: yaml
  label: WebsitePros Health API
  slug: websitepros-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websitepros/openapi/websitepros-health-api-openapi.yml
- filename: websitepros-sales-orders-api-openapi.yml
  format: yaml
  label: WebsitePros Sales Orders API
  slug: websitepros-sales-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websitepros/openapi/websitepros-sales-orders-api-openapi.yml
- filename: websitepros-service-orders-api-openapi.yml
  format: yaml
  label: WebsitePros Service Orders API
  slug: websitepros-service-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websitepros/openapi/websitepros-service-orders-api-openapi.yml
- filename: websitepros-sso-api-openapi.yml
  format: yaml
  label: WebsitePros SSO API
  slug: websitepros-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websitepros/openapi/websitepros-sso-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: web.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
  - zoom
hosts:
- cert_expires: Jan 25 04:00:42 2027 GMT
  host: www.web.com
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
- cert_expires: Mar  2 12:50:36 2027 GMT
  host: api-docs.intl.web.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.nts.web.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WebsitePros Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WebsitePros, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WebsitePros
provider_slug: websitepros
slug: websitepros-domain-security
source_filename: websitepros-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.web.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 04:00:42 2027 GMT\n  hsts: null\n- host: api-docs.intl.web.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:50:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nts.web.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: web.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - postman\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/websitepros/security/websitepros-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Website Builder
- Web Hosting
- Domains
- Small Business
- Digital Marketing
- E-Commerce
- Reseller
- Sales Orders
- Provisioning
- SSO
- Azure API Management
---
