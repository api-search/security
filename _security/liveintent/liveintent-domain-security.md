---
api_specs:
- filename: liveintent-api-references-api-openapi.yml
  format: yaml
  label: LiveIntent API references API
  slug: liveintent-api-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveintent/openapi/liveintent-api-references-api-openapi.yml
- filename: liveintent-audiences-api-openapi.yml
  format: yaml
  label: LiveIntent Audiences API
  slug: liveintent-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveintent/openapi/liveintent-audiences-api-openapi.yml
- filename: liveintent-eventtrackers-api-openapi.yml
  format: yaml
  label: LiveIntent Eventtrackers API
  slug: liveintent-eventtrackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveintent/openapi/liveintent-eventtrackers-api-openapi.yml
- filename: liveintent-legacy-api-openapi.yml
  format: yaml
  label: LiveIntent Legacy API
  slug: liveintent-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveintent/openapi/liveintent-legacy-api-openapi.yml
- filename: liveintent-search-api-openapi.yml
  format: yaml
  label: LiveIntent Search API
  slug: liveintent-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveintent/openapi/liveintent-search-api-openapi.yml
- filename: liveintent-trackers-api-openapi.yml
  format: yaml
  label: LiveIntent Trackers API
  slug: liveintent-trackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveintent/openapi/liveintent-trackers-api-openapi.yml
- filename: liveintent-urltrackers-api-openapi.yml
  format: yaml
  label: LiveIntent Urltrackers API
  slug: liveintent-urltrackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveintent/openapi/liveintent-urltrackers-api-openapi.yml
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
  domain: liveintent.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - notion
  - slack
hosts:
- cert_expires: Feb 11 19:17:44 2027 GMT
  host: www.liveintent.com
  hsts: true
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 08:10:25 2027 GMT
  host: support.liveintent.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: connect.liveintent.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LiveIntent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LiveIntent, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LiveIntent
provider_slug: liveintent
slug: liveintent-domain-security
source_filename: liveintent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.liveintent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:17:44 2027 GMT\n  hsts: true\n- host: support.liveintent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:10:25 2027 GMT\n  hsts: false\n- host: connect.liveintent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: liveintent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liveintent/security/liveintent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- AdTech
- Identity
- Email Marketing
- Audiences
- Publishers
- Marketers
- Data
---
