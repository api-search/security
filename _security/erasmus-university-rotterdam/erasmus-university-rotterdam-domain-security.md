---
api_specs:
- filename: erasmus-university-rotterdam-oai-pmh-api-openapi.yml
  format: yaml
  label: Erasmus University Rotterdam Oai Pmh API
  slug: erasmus-university-rotterdam-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/erasmus-university-rotterdam/openapi/erasmus-university-rotterdam-oai-pmh-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:cert@eur.nl"
  - 0 issuewild "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "harica.gr"
  - 0 issuewild "harica.gr"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: eur.nl
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - dropbox
  - google
  - miro
hosts:
- cert_expires: Feb 11 09:17:37 2027 GMT
  host: www.eur.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 11:55:32 2027 GMT
  host: api.eur.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 06:45:30 2027 GMT
  host: pure.eur.nl
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Erasmus University Rotterdam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Erasmus University Rotterdam, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Erasmus University Rotterdam
provider_slug: erasmus-university-rotterdam
slug: erasmus-university-rotterdam-domain-security
source_filename: erasmus-university-rotterdam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eur.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:17:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eur.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:55:32 2027 GMT\n  hsts: null\n- host: pure.eur.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:45:30 2027 GMT\n  hsts: null\ndomains:\n- domain: eur.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:cert@eur.nl\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"harica.gr\"\n  - 0 issuewild \"harica.gr\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - adobe\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/erasmus-university-rotterdam/security/erasmus-university-rotterdam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Netherlands
- Rotterdam
- Research
- Research Data
- Open Access
- Repository
- OAI-PMH
- Identity Federation
- Course Catalog
- LMS
---
