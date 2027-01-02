---
api_specs:
- filename: mareaalcalina-com-me-api-openapi.yml
  format: yaml
  label: Marea Alcalina Me API
  slug: mareaalcalina-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mareaalcalina-com/openapi/mareaalcalina-com-me-api-openapi.yml
- filename: mareaalcalina-com-storefronts-api-openapi.yml
  format: yaml
  label: Marea Alcalina Storefronts API
  slug: mareaalcalina-com-storefronts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mareaalcalina-com/openapi/mareaalcalina-com-storefronts-api-openapi.yml
- filename: mareaalcalina-com-users-api-openapi.yml
  format: yaml
  label: Marea Alcalina Users API
  slug: mareaalcalina-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mareaalcalina-com/openapi/mareaalcalina-com-users-api-openapi.yml
- filename: mareaalcalina-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Marea Alcalina Webhook Endpoints API
  slug: mareaalcalina-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mareaalcalina-com/openapi/mareaalcalina-com-webhook-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mareaalcalina.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - openai
hosts:
- cert_expires: May 31 00:50:06 2027 GMT
  host: mareaalcalina.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 09:13:59 2027 GMT
  host: docs.mareaalcalina.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 22 03:06:59 2027 GMT
  host: api.mareaalcalina.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Marea Alcalina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marea Alcalina, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Marea Alcalina
provider_slug: mareaalcalina-com
slug: mareaalcalina-com-domain-security
source_filename: mareaalcalina-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mareaalcalina.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 00:50:06 2027 GMT\n  hsts: false\n- host: docs.mareaalcalina.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 09:13:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mareaalcalina.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 03:06:59 2027 GMT\n  hsts: null\ndomains:\n- domain: mareaalcalina.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mareaalcalina-com/security/mareaalcalina-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
