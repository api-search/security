---
api_specs:
- filename: bounceexchange-contacts-api-openapi.yml
  format: yaml
  label: Bounceexchange Contacts API
  slug: bounceexchange-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bounceexchange/openapi/bounceexchange-contacts-api-openapi.yml
- filename: bounceexchange-createcontactactivities-api-openapi.yml
  format: yaml
  label: Bounceexchange Createcontactactivities API
  slug: bounceexchange-createcontactactivities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bounceexchange/openapi/bounceexchange-createcontactactivities-api-openapi.yml
- filename: bounceexchange-id-resolution-api-openapi.yml
  format: yaml
  label: Bounceexchange Id Resolution API
  slug: bounceexchange-id-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bounceexchange/openapi/bounceexchange-id-resolution-api-openapi.yml
- filename: bounceexchange-interaction-api-openapi.yml
  format: yaml
  label: Bounceexchange Interaction API
  slug: bounceexchange-interaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bounceexchange/openapi/bounceexchange-interaction-api-openapi.yml
- filename: bounceexchange-text-api-openapi.yml
  format: yaml
  label: Bounceexchange Text API
  slug: bounceexchange-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bounceexchange/openapi/bounceexchange-text-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: wunderkind.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wknd.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 19:15:55 2027 GMT
  host: www.wunderkind.co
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
- cert_expires: Feb 15 01:39:22 2027 GMT
  host: developer.wunderkind.co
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
- cert_expires: Feb  7 07:02:54 2027 GMT
  host: api.wknd.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bounceexchange Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bounceexchange, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bounceexchange
provider_slug: bounceexchange
slug: bounceexchange-domain-security
source_filename: bounceexchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wunderkind.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 19:15:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.wunderkind.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:39:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wknd.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:02:54 2027 GMT\n  hsts: null\ndomains:\n- domain: wunderkind.co\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - docusign\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wknd.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bounceexchange/security/bounceexchange-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
