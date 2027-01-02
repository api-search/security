---
api_specs:
- filename: google-firebase-availableprojects-api-openapi.yml
  format: yaml
  label: Google Firebase Available Projects API
  slug: google-firebase-availableprojects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-availableprojects-api-openapi.yml
- filename: google-firebase-jwks-api-openapi.yml
  format: yaml
  label: Google Firebase Jwks API
  slug: google-firebase-jwks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-jwks-api-openapi.yml
- filename: google-firebase-media-api-openapi.yml
  format: yaml
  label: Google Firebase Media API
  slug: google-firebase-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-media-api-openapi.yml
- filename: google-firebase-oauthclients-api-openapi.yml
  format: yaml
  label: Google Firebase OAUTH Clients API
  slug: google-firebase-oauthclients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-oauthclients-api-openapi.yml
- filename: google-firebase-operations-api-openapi.yml
  format: yaml
  label: Google Firebase Operations API
  slug: google-firebase-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-operations-api-openapi.yml
- filename: google-firebase-projects-api-openapi.yml
  format: yaml
  label: Google Firebase Projects API
  slug: google-firebase-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-firebase/openapi/google-firebase-projects-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: googleapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: firebase.google.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:04 2027 GMT
  host: identitytoolkit.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:04 2027 GMT
  host: firebasehosting.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Firebase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Firebase, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Firebase
provider_slug: google-firebase
slug: google-firebase-domain-security
source_filename: google-firebase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: firebase.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: identitytoolkit.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:04 2027 GMT\n  hsts: null\n- host: firebasehosting.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:04 2027 GMT\n  hsts: null\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n \
  \ dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: googleapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-firebase/security/google-firebase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Authentication
- Backend-as-a-Service
- Cloud Messaging
- Google Cloud
- Hosting
- Mobile
- Real-Time Database
- Identity Federation
---
