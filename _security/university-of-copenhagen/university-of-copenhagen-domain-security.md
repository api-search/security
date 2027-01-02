---
api_specs:
- filename: university-of-copenhagen-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Copenhagen OAI PMH API
  slug: university-of-copenhagen-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-copenhagen/openapi/university-of-copenhagen-oai-pmh-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "harica.gr"
  - 0 issue "amazon.com"
  - 0 issuewild "harica.gr"
  - 0 issue "sectigo.com"
  - 0 issue "comodoca.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ku.dk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wayf.dk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  4 03:17:45 2027 GMT
  host: www.ku.dk
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 10:11:52 2027 GMT
  host: www.wayf.dk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: id.ku.dk
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Copenhagen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Copenhagen, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: University of Copenhagen
provider_slug: university-of-copenhagen
slug: university-of-copenhagen-domain-security
source_filename: university-of-copenhagen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ku.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 03:17:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: www.wayf.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:11:52 2027 GMT\n  hsts: false\n- host: id.ku.dk\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ku.dk\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"harica.gr\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: wayf.dk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-copenhagen/security/university-of-copenhagen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Research
- Denmark
- Nordic
- Open Source
- Research Data
- Research Repository
- Identity Federation
- OAI-PMH
- Open Data
- Research Computing
- Course Catalog
- Biodiversity
---
