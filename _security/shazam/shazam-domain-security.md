---
api_specs:
- filename: shazam-albums-api-openapi.yml
  format: yaml
  label: Shazam Albums API
  slug: shazam-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shazam/openapi/shazam-albums-api-openapi.yml
- filename: shazam-artists-api-openapi.yml
  format: yaml
  label: Shazam Artists API
  slug: shazam-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shazam/openapi/shazam-artists-api-openapi.yml
- filename: shazam-charts-api-openapi.yml
  format: yaml
  label: Shazam Charts API
  slug: shazam-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shazam/openapi/shazam-charts-api-openapi.yml
- filename: shazam-recognition-api-openapi.yml
  format: yaml
  label: Shazam Recognition API
  slug: shazam-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shazam/openapi/shazam-recognition-api-openapi.yml
- filename: shazam-search-api-openapi.yml
  format: yaml
  label: Shazam Search API
  slug: shazam-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shazam/openapi/shazam-search-api-openapi.yml
- filename: shazam-tracks-api-openapi.yml
  format: yaml
  label: Shazam Tracks API
  slug: shazam-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shazam/openapi/shazam-tracks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:contact_pki@apple.com"
  - 0 issue "pki.apple.com"
  - 0 issuewild "pki.apple.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shazam.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - miro
- bimi: true
  caa:
  - 0 issue "pki.apple.com"
  - 0 issuewild "pki.apple.com"
  - 0 iodef "mailto:contact_pki@apple.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apple.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - miro
  - webex
hosts:
- cert_expires: Feb 11 20:20:37 2027 GMT
  host: www.shazam.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 18:46:03 2027 GMT
  host: developer.apple.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 19:48:34 2027 GMT
  host: amp.shazam.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shazam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shazam, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shazam
provider_slug: shazam
slug: shazam-domain-security
source_filename: shazam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shazam.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:20:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.apple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:46:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: amp.shazam.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:48:34 2027 GMT\n  hsts: null\ndomains:\n- domain: shazam.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:contact_pki@apple.com\"\n  - 0 issue \"pki.apple.com\"\n  - 0 issuewild \"pki.apple.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apple.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.apple.com\"\n  - 0 issuewild \"pki.apple.com\"\n  - 0 iodef \"mailto:contact_pki@apple.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - miro\n  - webex\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shazam/security/shazam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Audio Recognition
- Song Identification
- Charts
- Artists
- Tracks
- Fingerprinting
- Audio
---
