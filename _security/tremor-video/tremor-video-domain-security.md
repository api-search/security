---
api_specs:
- filename: tremor-video.postman_collection.json
  format: json
  label: Nexxen DSP API
  slug: nexxen-dsp-api
  spec_type: Postman
  url: https://artifacts.apis.io/tremor-video/collections/tremor-video.postman_collection.json
- filename: tremor-video.postman_collection.json
  format: json
  label: Nexxen DSP Token Service
  slug: nexxen-dsp-token-service
  spec_type: Postman
  url: https://artifacts.apis.io/tremor-video/collections/tremor-video.postman_collection.json
- filename: tremor-video.postman_collection.json
  format: json
  label: Nexxen DSP Reporting API
  slug: nexxen-dsp-reporting-api
  spec_type: Postman
  url: https://artifacts.apis.io/tremor-video/collections/tremor-video.postman_collection.json
- filename: tremor-video.postman_collection.json
  format: json
  label: Nexxen DSP Device API
  slug: nexxen-dsp-device-api
  spec_type: Postman
  url: https://artifacts.apis.io/tremor-video/collections/tremor-video.postman_collection.json
- filename: tremor-video.postman_collection.json
  format: json
  label: Nexxen DSP Location API
  slug: nexxen-dsp-location-api
  spec_type: Postman
  url: https://artifacts.apis.io/tremor-video/collections/tremor-video.postman_collection.json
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
  domain: nexxen.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
- bimi: true
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@postman.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: postman.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - postman
  - stripe
  - zoom
hosts:
- cert_expires: Jan 18 12:02:02 2027 GMT
  host: nexxen.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:59:30 2027 GMT
  host: www.postman.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 17:22:08 2027 GMT
  host: services.amobee.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tremor Video Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tremor Video, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tremor Video
provider_slug: tremor-video
slug: tremor-video-domain-security
source_filename: tremor-video-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nexxen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:02:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.postman.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:59:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: services.amobee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:22:08 2027 GMT\n  hsts: null\ndomains:\n- domain: nexxen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: postman.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@postman.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tremor-video/security/tremor-video-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- MarTech
- Advertising
- AdTech
- DSP
- Programmatic
- CTV
- Video Advertising
---
