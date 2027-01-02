---
api_specs:
- filename: programmableweb-openapi-generated.yml
  format: yaml
  label: ProgrammableWeb API
  slug: programmableweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/programmableweb/openapi/_ae-authored/programmableweb-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:caa-violations@salesforce.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: programmableweb.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: archive.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- host: www.programmableweb.com
  https: false
  https_record:
    present: false
- cert_expires: Feb  9 22:02:42 2027 GMT
  host: web.archive.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ProgrammableWeb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProgrammableWeb, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ProgrammableWeb
provider_slug: programmableweb
slug: programmableweb-domain-security
source_filename: programmableweb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.programmableweb.com\n  https_record:\n    present: false\n  https: false\n- host: web.archive.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:02:42 2027 GMT\n  hsts: false\ndomains:\n- domain: programmableweb.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:caa-violations@salesforce.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: archive.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/programmableweb/security/programmableweb-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- API Aggregation
- API Directory
- API Discovery
- Archived
- Developer Resources
- Mashups
- Defunct
---
