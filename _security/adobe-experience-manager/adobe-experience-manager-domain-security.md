---
api_specs:
- filename: adobe-experience-manager-launches-api-openapi.yml
  format: yaml
  label: Adobe Experience Manager Launches API
  slug: adobe-experience-manager-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-experience-manager/openapi/adobe-experience-manager-launches-api-openapi.yml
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
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adobeaemcloud.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 23 23:59:59 2027 GMT
  host: business.adobe.com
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
- host: author-<tenant>.adobeaemcloud.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adobe Experience Manager Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adobe Experience Manager, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adobe Experience Manager
provider_slug: adobe-experience-manager
slug: adobe-experience-manager-domain-security
source_filename: adobe-experience-manager-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: business.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: developer.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: author-<tenant>.adobeaemcloud.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: adobe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - facebook\n  - github\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: adobeaemcloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adobe-experience-manager/security/adobe-experience-manager-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Content Management
- Enterprise CMS
- Digital Asset Management
- Headless CMS
- Content Fragments
- Adaptive Forms
---
