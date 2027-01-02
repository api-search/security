---
api_specs:
- filename: augmentt-customers-api-openapi.yml
  format: yaml
  label: Augmentt Customers API
  slug: augmentt-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augmentt/openapi/augmentt-customers-api-openapi.yml
- filename: augmentt-licensing-api-openapi.yml
  format: yaml
  label: Augmentt Licensing API
  slug: augmentt-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augmentt/openapi/augmentt-licensing-api-openapi.yml
- filename: augmentt-security-reports-api-openapi.yml
  format: yaml
  label: Augmentt Security Reports API
  slug: augmentt-security-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augmentt/openapi/augmentt-security-reports-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 iodef "mailto:security@augmentt.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: augmentt.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb  8 23:16:39 2027 GMT
  host: www.augmentt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 14 04:43:40 2027 GMT
  host: api.augmentt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  4 23:59:59 2027 GMT
  host: support.augmentt.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Augmentt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Augmentt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Augmentt
provider_slug: augmentt
slug: augmentt-domain-security
source_filename: augmentt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.augmentt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:16:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.augmentt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 04:43:40 2027 GMT\n  hsts: null\n- host: support.augmentt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: augmentt.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 iodef \"mailto:security@augmentt.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - apple\n  - atlassian\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/augmentt/security/augmentt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- MSP
- Microsoft 365
- SaaS Management
- SaaS Security
- Shadow IT
- Security Posture
- Compliance
- License Management
- Multi-Tenant
- Reporting
---
