---
api_specs:
- filename: westgold-resources-default-api-openapi.yml
  format: yaml
  label: Westgold Resources ... API
  slug: westgold-resources-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westgold-resources/openapi/westgold-resources-default-api-openapi.yml
- filename: westgold-resources-provisioning-api-openapi.yml
  format: yaml
  label: Westgold Resources Provisioning API
  slug: westgold-resources-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/westgold-resources/openapi/westgold-resources-provisioning-api-openapi.yml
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
  domain: westgold.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "certainly.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudinary.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - miro
  - openai
hosts:
- cert_expires: Feb 16 01:07:53 2027 GMT
  host: www.westgold.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 19:44:17 2027 GMT
  host: cloudinary.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 00:05:59 2027 GMT
  host: api.cloudinary.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Westgold Resources Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Westgold Resources, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Westgold Resources
provider_slug: westgold-resources
slug: westgold-resources-domain-security
source_filename: westgold-resources-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.westgold.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 01:07:53 2027 GMT\n  hsts: null\n- host: cloudinary.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 19:44:17 2027 GMT\n  hsts: false\n- host: api.cloudinary.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 00:05:59 2027 GMT\n  hsts: null\ndomains:\n- domain: westgold.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudinary.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/westgold-resources/security/westgold-resources-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Gold
- Mining
- Australia
- ASX
- Natural Resources
---
