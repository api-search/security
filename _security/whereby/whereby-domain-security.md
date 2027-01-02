---
api_specs:
- filename: whereby-insights-api-openapi.yml
  format: yaml
  label: Whereby Insights API
  slug: whereby-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whereby/openapi/whereby-insights-api-openapi.yml
- filename: whereby-meetings-api-openapi.yml
  format: yaml
  label: Whereby Meetings API
  slug: whereby-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whereby/openapi/whereby-meetings-api-openapi.yml
- filename: whereby-recordings-api-openapi.yml
  format: yaml
  label: Whereby Recordings API
  slug: whereby-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whereby/openapi/whereby-recordings-api-openapi.yml
- filename: whereby-rooms-api-openapi.yml
  format: yaml
  label: Whereby Rooms API
  slug: whereby-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whereby/openapi/whereby-rooms-api-openapi.yml
- filename: whereby-summaries-api-openapi.yml
  format: yaml
  label: Whereby Summaries API
  slug: whereby-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whereby/openapi/whereby-summaries-api-openapi.yml
- filename: whereby-transcriptions-api-openapi.yml
  format: yaml
  label: Whereby Transcriptions API
  slug: whereby-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whereby/openapi/whereby-transcriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "certainly.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@whereby.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whereby.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@whereby.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whereby.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: whereby.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: api.whereby.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Whereby Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whereby, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Whereby
provider_slug: whereby
slug: whereby-domain-security
source_filename: whereby-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whereby.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.whereby.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: whereby.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"certainly.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@whereby.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: whereby.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@whereby.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whereby/security/whereby-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Video
- Communications
- Real-Time
- WebRTC
- Embedded
- Meetings
- Collaboration
---
