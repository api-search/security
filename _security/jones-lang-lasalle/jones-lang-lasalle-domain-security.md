---
api_specs:
- filename: jones-lang-lasalle-assets-api-openapi.yml
  format: yaml
  label: Jones Lang LaSalle Assets API
  slug: jones-lang-lasalle-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jones-lang-lasalle/openapi/jones-lang-lasalle-assets-api-openapi.yml
- filename: jones-lang-lasalle-contacts-api-openapi.yml
  format: yaml
  label: Jones Lang LaSalle Contacts API
  slug: jones-lang-lasalle-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jones-lang-lasalle/openapi/jones-lang-lasalle-contacts-api-openapi.yml
- filename: jones-lang-lasalle-locations-api-openapi.yml
  format: yaml
  label: Jones Lang LaSalle Locations API
  slug: jones-lang-lasalle-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jones-lang-lasalle/openapi/jones-lang-lasalle-locations-api-openapi.yml
- filename: jones-lang-lasalle-work-orders-api-openapi.yml
  format: yaml
  label: Jones Lang LaSalle Work Orders API
  slug: jones-lang-lasalle-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jones-lang-lasalle/openapi/jones-lang-lasalle-work-orders-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jll.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - postman
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: corrigo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: www.jll.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 18:43:58 2027 GMT
  host: developer.corrigo.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 26 23:59:59 2027 GMT
  host: am-ce98c.corrigo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jones Lang LaSalle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jones Lang LaSalle, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jones Lang LaSalle
provider_slug: jones-lang-lasalle
slug: jones-lang-lasalle-domain-security
source_filename: jones-lang-lasalle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jll.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.corrigo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:43:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: am-ce98c.corrigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: jll.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - postman\n  - twilio\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: corrigo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jones-lang-lasalle/security/jones-lang-lasalle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commercial Real Estate
- Facility Management
- Asset Management
- Work Orders
- Fortune 500
---
