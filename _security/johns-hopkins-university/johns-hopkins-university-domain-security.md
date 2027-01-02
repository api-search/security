---
api_specs:
- filename: johns-hopkins-university-classes-api-openapi.yml
  format: yaml
  label: Johns Hopkins University SIS Classes API
  slug: johns-hopkins-university-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johns-hopkins-university/openapi/johns-hopkins-university-classes-api-openapi.yml
- filename: johns-hopkins-university-codes-api-openapi.yml
  format: yaml
  label: Johns Hopkins University SIS Codes API
  slug: johns-hopkins-university-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johns-hopkins-university/openapi/johns-hopkins-university-codes-api-openapi.yml
- filename: johns-hopkins-university-content-api-openapi.yml
  format: yaml
  label: Johns Hopkins University Content API
  slug: johns-hopkins-university-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johns-hopkins-university/openapi/johns-hopkins-university-content-api-openapi.yml
- filename: johns-hopkins-university-taxonomy-api-openapi.yml
  format: yaml
  label: Johns Hopkins University Taxonomy API
  slug: johns-hopkins-university-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johns-hopkins-university/openapi/johns-hopkins-university-taxonomy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: jhu.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - openai
- bimi: false
  caa:
  - 0 issue "emsign.com"
  - 0 issue "ssl.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: jh.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  2 22:54:29 2027 GMT
  host: www.jhu.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 10:11:03 2027 GMT
  host: sis.jhu.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 14:49:42 2027 GMT
  host: api.jh.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Johns Hopkins University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Johns Hopkins University, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Johns Hopkins University
provider_slug: johns-hopkins-university
slug: johns-hopkins-university-domain-security
source_filename: johns-hopkins-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jhu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 22:54:29 2027 GMT\n  hsts: null\n- host: sis.jhu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:11:03 2027 GMT\n  hsts: null\n- host: api.jh.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:49:42 2027 GMT\n  hsts: false\ndomains:\n- domain: jhu.edu\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: jh.edu\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"emsign.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/johns-hopkins-university/security/johns-hopkins-university-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- United States
- Private Research University
- Association of American Universities
- Research
- Research Data
- Course Catalog
- Identity Federation
- OAI-PMH
- Research Repository
- News
---
