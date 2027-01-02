---
api_specs:
- filename: adobe-premiere-library-service-api-openapi.yml
  format: yaml
  label: Adobe Premiere Pro Library Service API
  slug: adobe-premiere-library-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-premiere/openapi/adobe-premiere-library-service-api-openapi.yml
- filename: adobe-premiere-library-service-bookmarks-api-openapi.yml
  format: yaml
  label: Adobe Premiere Pro Library Service - Bookmarks API
  slug: adobe-premiere-library-service-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-premiere/openapi/adobe-premiere-library-service-bookmarks-api-openapi.yml
- filename: adobe-premiere-library-service-public-api-openapi.yml
  format: yaml
  label: Adobe Premiere Pro Library Service - Public API
  slug: adobe-premiere-library-service-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-premiere/openapi/adobe-premiere-library-service-public-api-openapi.yml
- filename: adobe-premiere-elements-api-openapi.yml
  format: yaml
  label: Adobe Premiere Pro Elements API
  slug: adobe-premiere-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-premiere/openapi/adobe-premiere-elements-api-openapi.yml
- filename: adobe-premiere-libraries-api-openapi.yml
  format: yaml
  label: Adobe Premiere Pro Libraries API
  slug: adobe-premiere-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-premiere/openapi/adobe-premiere-libraries-api-openapi.yml
- filename: adobe-premiere-representations-api-openapi.yml
  format: yaml
  label: Adobe Premiere Pro Representations API
  slug: adobe-premiere-representations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-premiere/openapi/adobe-premiere-representations-api-openapi.yml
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
  domain: adobe.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - facebook
  - github
  - google
  - miro
  - openai
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adobe.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 23 23:59:59 2027 GMT
  host: www.adobe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 23:59:59 2027 GMT
  host: developer.adobe.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: cc-libraries.adobe.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adobe Premiere Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adobe Premiere Pro, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adobe Premiere Pro
provider_slug: adobe-premiere
slug: adobe-premiere-domain-security
source_filename: adobe-premiere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: developer.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: cc-libraries.adobe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: adobe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - facebook\n  - github\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: adobe.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adobe-premiere/security/adobe-premiere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Adobe
- Automation
- Creative Cloud
- Media
- Premiere Pro
- Video Editing
- Video Production
---
