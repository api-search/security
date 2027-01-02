---
api_specs:
- filename: openapi.yml
  format: yaml
  label: iHeartRadio Catalog API
  slug: iheartradio-catalog-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/iheart-radio/refs/heads/main/openapi.yml
- filename: openapi.yml
  format: yaml
  label: iHeartRadio Live Stations API
  slug: iheartradio-live-stations-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/iheart-radio/refs/heads/main/openapi.yml
- filename: openapi.yml
  format: yaml
  label: iHeartRadio Podcasts API
  slug: iheartradio-podcasts-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/iheart-radio/refs/heads/main/openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: iheart.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - facebook
  - google
hosts:
- cert_expires: Mar  6 18:30:15 2027 GMT
  host: www.iheart.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.iheart.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  6 18:30:15 2027 GMT
  host: api.iheart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: iHeartRadio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iHeartRadio, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: iHeartRadio
provider_slug: iheart-radio
slug: iheart-radio-domain-security
source_filename: iheart-radio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iheart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 18:30:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.iheart.com\n  https_record:\n    present: false\n  https: false\n- host: api.iheart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 18:30:15 2027 GMT\n  hsts: null\ndomains:\n- domain: iheart.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iheart-radio/security/iheart-radio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Radio
- Podcasts
- Music
- Streaming
- Audio
- Live Radio
- Digital Media
---
