---
api_specs:
- filename: lucidchart-groups-api-openapi.yml
  format: yaml
  label: Lucidchart Groups API
  slug: lucidchart-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucidchart/openapi/lucidchart-groups-api-openapi.yml
- filename: lucidchart-schemas-api-openapi.yml
  format: yaml
  label: Lucidchart Schemas API
  slug: lucidchart-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucidchart/openapi/lucidchart-schemas-api-openapi.yml
- filename: lucidchart-service-provider-config-api-openapi.yml
  format: yaml
  label: Lucidchart Service Provider Config API
  slug: lucidchart-service-provider-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucidchart/openapi/lucidchart-service-provider-config-api-openapi.yml
- filename: lucidchart-users-api-openapi.yml
  format: yaml
  label: Lucidchart Users API
  slug: lucidchart-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucidchart/openapi/lucidchart-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lucidchart.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lucid.co
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - openai
hosts:
- cert_expires: Mar 11 05:37:27 2027 GMT
  host: www.lucidchart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 02:42:44 2027 GMT
  host: developer.lucid.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 21:35:11 2027 GMT
  host: api.lucid.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lucidchart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lucidchart, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lucidchart
provider_slug: lucidchart
slug: lucidchart-domain-security
source_filename: lucidchart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lucidchart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 05:37:27 2027 GMT\n  hsts: null\n- host: developer.lucid.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 02:42:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lucid.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 21:35:11 2027 GMT\n  hsts: null\ndomains:\n- domain: lucidchart.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lucid.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - openai\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lucidchart/security/lucidchart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Productivity
- Diagramming
- Visualization
- Visual Workspace
- Software-as-a-Service
---
