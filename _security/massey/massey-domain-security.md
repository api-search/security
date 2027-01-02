---
api_specs:
- filename: massey-core-api-openapi.yml
  format: yaml
  label: Massey University Core API
  slug: massey-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/massey/openapi/massey-core-api-openapi.yml
- filename: massey-discovery-api-openapi.yml
  format: yaml
  label: Massey University Discovery API
  slug: massey-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/massey/openapi/massey-discovery-api-openapi.yml
- filename: massey-news-api-openapi.yml
  format: yaml
  label: Massey University News API
  slug: massey-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/massey/openapi/massey-news-api-openapi.yml
- filename: massey-root-api-openapi.yml
  format: yaml
  label: Massey University Root API
  slug: massey-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/massey/openapi/massey-root-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:certificates@massey.ac.nz"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: massey.ac.nz
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: refeds.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.massey.ac.nz
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 14:38:36 2027 GMT
  host: met.refeds.org
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: idp.massey.ac.nz
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Massey University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Massey University, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Massey University
provider_slug: massey
slug: massey-domain-security
source_filename: massey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.massey.ac.nz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: false\n- host: met.refeds.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  6 14:38:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: idp.massey.ac.nz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: massey.ac.nz\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:certificates@massey.ac.nz\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: refeds.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/massey/security/massey-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- New Zealand
- Research
- Research Data
- Open Access
- Institutional Repository
- OAI-PMH
- DSpace
- Identity Federation
- Shibboleth
- SAML
- DataCite
- Crossref
- Library
---
