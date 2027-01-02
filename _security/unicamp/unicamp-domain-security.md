---
api_specs:
- filename: unicamp-authorization-api-openapi.yml
  format: yaml
  label: University of Campinas Authorization API
  slug: unicamp-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicamp/openapi/unicamp-authorization-api-openapi.yml
- filename: unicamp-support-api-openapi.yml
  format: yaml
  label: University of Campinas Support API
  slug: unicamp-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicamp/openapi/unicamp-support-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  - 0 issue "amazon.com"
  - 0 issue "awstrust.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: unicamp.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
hosts:
- cert_expires: May 29 18:58:21 2027 GMT
  host: www.unicamp.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  2 13:06:37 2027 GMT
  host: redu.unicamp.br
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 18:58:21 2027 GMT
  host: www.dados.unicamp.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: University of Campinas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Campinas, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: University of Campinas
provider_slug: unicamp
slug: unicamp-domain-security
source_filename: unicamp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unicamp.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 18:58:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: redu.unicamp.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 13:06:37 2027 GMT\n  hsts: false\n- host: www.dados.unicamp.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 18:58:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unicamp.br\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue\
  \ \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unicamp/security/unicamp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- Brazil
- Latin America
- Research Data
- Open Data
- Research Repository
- Identity Federation
- OAI-PMH
- Dataverse
- Course Catalog
---
