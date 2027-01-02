---
api_specs:
- filename: mindmeister-com-files-api-openapi.yml
  format: yaml
  label: MindMeister Files API
  slug: mindmeister-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-files-api-openapi.yml
- filename: mindmeister-com-map-images-api-openapi.yml
  format: yaml
  label: MindMeister Map Images API
  slug: mindmeister-com-map-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-map-images-api-openapi.yml
- filename: mindmeister-com-maps-api-openapi.yml
  format: yaml
  label: MindMeister Maps API
  slug: mindmeister-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-maps-api-openapi.yml
- filename: mindmeister-com-user-preferences-api-openapi.yml
  format: yaml
  label: MindMeister User Preferences API
  slug: mindmeister-com-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-user-preferences-api-openapi.yml
- filename: mindmeister-com-users-api-openapi.yml
  format: yaml
  label: MindMeister Users API
  slug: mindmeister-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmeister-com/openapi/mindmeister-com-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mindmeister.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
hosts:
- cert_expires: Feb 11 14:16:06 2027 GMT
  host: www.mindmeister.com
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
- cert_expires: Jan 29 21:27:48 2027 GMT
  host: developers.mindmeister.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MindMeister Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MindMeister, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: MindMeister
provider_slug: mindmeister-com
slug: mindmeister-com-domain-security
source_filename: mindmeister-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mindmeister.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:16:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.mindmeister.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:27:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mindmeister.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/mindmeister-com/security/mindmeister-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Mind Mapping
- Collaboration
- Productivity
- Artificial Intelligence
- Education
- Enterprise
---
