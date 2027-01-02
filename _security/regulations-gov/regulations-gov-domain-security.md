---
api_specs:
- filename: regulations-gov-comment-submission-utilities-api-openapi.yml
  format: yaml
  label: Regulations.gov comment submission utilities API
  slug: regulations-gov-comment-submission-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulations-gov/openapi/regulations-gov-comment-submission-utilities-api-openapi.yml
- filename: regulations-gov-comments-api-openapi.yml
  format: yaml
  label: Regulations.gov Comments API
  slug: regulations-gov-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulations-gov/openapi/regulations-gov-comments-api-openapi.yml
- filename: regulations-gov-dockets-api-openapi.yml
  format: yaml
  label: Regulations.gov Dockets API
  slug: regulations-gov-dockets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulations-gov/openapi/regulations-gov-dockets-api-openapi.yml
- filename: regulations-gov-documents-api-openapi.yml
  format: yaml
  label: Regulations.gov Documents API
  slug: regulations-gov-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulations-gov/openapi/regulations-gov-documents-api-openapi.yml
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
  dnssec_validated: true
  domain: regulations.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "entrust.net"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: gsa.gov
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: www.regulations.gov
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 10:21:20 2027 GMT
  host: open.gsa.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 17:21:13 2027 GMT
  host: api.regulations.gov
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
name: Regulations.gov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Regulations.gov, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Regulations.gov
provider_slug: regulations-gov
slug: regulations-gov-domain-security
source_filename: regulations-gov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.regulations.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: null\n- host: open.gsa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:21:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.regulations.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:21:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: regulations.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: gsa.gov\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"entrust.net\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - webex\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regulations-gov/security/regulations-gov-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Federal Rulemaking
- Public Comments
- Regulatory
- Dockets
- GSA
- Open Data
- Government Data
---
