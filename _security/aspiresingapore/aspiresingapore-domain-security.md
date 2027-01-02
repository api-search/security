---
api_specs:
- filename: aspiresingapore-public-api-openapi.yml
  format: yaml
  label: Aspiresingapore Public API
  slug: aspiresingapore-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspiresingapore/openapi/aspiresingapore-public-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: aspireapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - notion
hosts:
- cert_expires: May 26 06:29:29 2027 GMT
  host: aspireapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 05:24:18 2027 GMT
  host: docs.api.aspireapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: api.aspireapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aspiresingapore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aspiresingapore, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Aspiresingapore
provider_slug: aspiresingapore
slug: aspiresingapore-domain-security
source_filename: aspiresingapore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aspireapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 06:29:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.api.aspireapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:24:18 2027 GMT\n  hsts: false\n- host: api.aspireapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aspireapp.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - facebook\n\
  \  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aspiresingapore/security/aspiresingapore-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Banking
- Singapore
- Software-as-a-Service
---
