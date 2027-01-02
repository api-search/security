---
api_specs:
- filename: apple-keynote-export-api-openapi.yml
  format: yaml
  label: Apple Keynote Export API
  slug: apple-keynote-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple-keynote/openapi/apple-keynote-export-api-openapi.yml
- filename: apple-keynote-presentations-api-openapi.yml
  format: yaml
  label: Apple Keynote Presentations API
  slug: apple-keynote-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple-keynote/openapi/apple-keynote-presentations-api-openapi.yml
- filename: apple-keynote-slides-api-openapi.yml
  format: yaml
  label: Apple Keynote Slides API
  slug: apple-keynote-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple-keynote/openapi/apple-keynote-slides-api-openapi.yml
- filename: apple-keynote-themes-api-openapi.yml
  format: yaml
  label: Apple Keynote Themes API
  slug: apple-keynote-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple-keynote/openapi/apple-keynote-themes-api-openapi.yml
description: ''
domains:
- bimi: true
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
  domain: icloud.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 13 17:54:00 2027 GMT
  host: www.apple.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 18 18:18:34 2027 GMT
  host: www.icloud.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apple Keynote Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apple Keynote, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apple Keynote
provider_slug: apple-keynote
slug: apple-keynote-domain-security
source_filename: apple-keynote-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 17:54:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.apple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:46:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.icloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 18:18:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apple.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:contact_pki@apple.com\"\n  - 0 issue \"pki.apple.com\"\n  - 0 issuewild \"pki.apple.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - miro\n\
  \  - webex\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: icloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.apple.com\"\n  - 0 issuewild \"pki.apple.com\"\n  - 0 iodef \"mailto:contact_pki@apple.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apple-keynote/security/apple-keynote-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apple
- Design
- I Work
- Presentations
- Productivity
- Slides
---
