---
api_specs:
- filename: swagger.json
  format: json
  label: NPR Listening
  slug: listening
  spec_type: OpenAPI
  url: https://listening.api.npr.org/v2/swagger.json
- filename: npr-authorization-api-openapi.yml
  format: yaml
  label: NPR Authorization API
  slug: npr-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npr/openapi/npr-authorization-api-openapi.yml
- filename: npr-identity-api-openapi.yml
  format: yaml
  label: NPR Identity API
  slug: npr-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npr/openapi/npr-identity-api-openapi.yml
- filename: npr-stationfinder-api-openapi.yml
  format: yaml
  label: NPR Stationfinder API
  slug: npr-stationfinder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npr/openapi/npr-stationfinder-api-openapi.yml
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
  domain: npr.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Feb  9 18:56:13 2027 GMT
  host: www.npr.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: dev.npr.org
  https: false
  https_record:
    present: false
- cert_expires: Jun 24 20:46:10 2027 GMT
  host: listening.api.npr.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NPR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NPR, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NPR
provider_slug: npr
slug: npr-domain-security
source_filename: npr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.npr.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:56:13 2027 GMT\n  hsts: null\n- host: dev.npr.org\n  https_record:\n    present: false\n  https: false\n- host: listening.api.npr.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 24 20:46:10 2027 GMT\n  hsts: null\ndomains:\n- domain: npr.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/npr/security/npr-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Media
- News
- Radio
---
