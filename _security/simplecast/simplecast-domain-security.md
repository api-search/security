---
api_specs:
- filename: simplecast-analytics-api-openapi.yml
  format: yaml
  label: Simplecast Analytics API
  slug: simplecast-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplecast/openapi/simplecast-analytics-api-openapi.yml
- filename: simplecast-distribution-api-openapi.yml
  format: yaml
  label: Simplecast Distribution API
  slug: simplecast-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplecast/openapi/simplecast-distribution-api-openapi.yml
- filename: simplecast-episodes-api-openapi.yml
  format: yaml
  label: Simplecast Episodes API
  slug: simplecast-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplecast/openapi/simplecast-episodes-api-openapi.yml
- filename: simplecast-metadata-api-openapi.yml
  format: yaml
  label: Simplecast Metadata API
  slug: simplecast-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplecast/openapi/simplecast-metadata-api-openapi.yml
- filename: simplecast-podcasts-api-openapi.yml
  format: yaml
  label: Simplecast Podcasts API
  slug: simplecast-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplecast/openapi/simplecast-podcasts-api-openapi.yml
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
  domain: simplecast.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Feb  7 14:19:17 2027 GMT
  host: www.simplecast.com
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
- cert_expires: Jan 29 05:48:42 2027 GMT
  host: apidocs.simplecast.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: api.simplecast.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Simplecast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simplecast, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Simplecast
provider_slug: simplecast
slug: simplecast-domain-security
source_filename: simplecast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.simplecast.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:19:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.simplecast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 05:48:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.simplecast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: simplecast.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplecast/security/simplecast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Podcasts
- Podcast Hosting
- Podcast Distribution
- Podcast Analytics
- Audio
- Media
- SiriusXM Media
---
