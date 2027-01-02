---
api_specs:
- filename: university-of-geneva-access-api-openapi.yml
  format: yaml
  label: Yareta Access API
  slug: university-of-geneva-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-geneva/openapi/university-of-geneva-access-api-openapi.yml
- filename: university-of-geneva-ingest-api-openapi.yml
  format: yaml
  label: Yareta Ingest API
  slug: university-of-geneva-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-geneva/openapi/university-of-geneva-ingest-api-openapi.yml
- filename: university-of-geneva-oai-pmh-api-openapi.yml
  format: yaml
  label: Yareta OAI-PMH Provider API
  slug: university-of-geneva-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-geneva/openapi/university-of-geneva-oai-pmh-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: unige.ch
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - cisco
  - google
  - microsoft
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com; account=88646c566474fb435c2a73b7e885f93cee64611d831bca6d567ff2f5f8de6d76"
  - 0 issue "digicert.com; account=88646c566474fb435c2a73b7e885f93cee64611d831bca6d567ff2f5f8de6d76"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: switch.ch
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: www.unige.ch
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: www.switch.ch
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: metadata.aai.switch.ch
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Geneva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Geneva, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: University of Geneva
provider_slug: university-of-geneva
slug: university-of-geneva-domain-security
source_filename: university-of-geneva-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unige.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\n- host: www.switch.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: metadata.aai.switch.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: unige.ch\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - cisco\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: switch.ch\n\
  \  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com; account=88646c566474fb435c2a73b7e885f93cee64611d831bca6d567ff2f5f8de6d76\"\n  - 0 issue \"digicert.com; account=88646c566474fb435c2a73b7e885f93cee64611d831bca6d567ff2f5f8de6d76\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-geneva/security/university-of-geneva-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- Open Science
- Research Data
- Institutional Repository
- Research Repository
- Identity Federation
- OAI-PMH
- Switzerland
- Europe
---
