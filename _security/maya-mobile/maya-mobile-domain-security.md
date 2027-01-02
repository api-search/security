---
api_specs:
- filename: maya-mobile-esims-api-openapi.yml
  format: yaml
  label: Maya Mobile eSIMs API
  slug: maya-mobile-esims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maya-mobile/openapi/maya-mobile-esims-api-openapi.yml
- filename: maya-mobile-orders-api-openapi.yml
  format: yaml
  label: Maya Mobile Orders API
  slug: maya-mobile-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maya-mobile/openapi/maya-mobile-orders-api-openapi.yml
- filename: maya-mobile-plans-api-openapi.yml
  format: yaml
  label: Maya Mobile Plans API
  slug: maya-mobile-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maya-mobile/openapi/maya-mobile-plans-api-openapi.yml
- filename: maya-mobile-usage-api-openapi.yml
  format: yaml
  label: Maya Mobile Usage API
  slug: maya-mobile-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maya-mobile/openapi/maya-mobile-usage-api-openapi.yml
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
  domain: maya.net
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  2 19:24:37 2027 GMT
  host: maya.net
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.maya.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Maya Mobile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maya Mobile, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Maya Mobile
provider_slug: maya-mobile
slug: maya-mobile-domain-security
source_filename: maya-mobile-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maya.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 19:24:37 2027 GMT\n  hsts: false\n- host: api.maya.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: maya.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maya-mobile/security/maya-mobile-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- eSIM
- Connectivity
- Mobile Data
- Roaming
- Telecommunications
---
