---
api_specs:
- filename: sensedia-accounts-api-openapi.yml
  format: yaml
  label: Sensedia Accounts API
  slug: sensedia-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensedia/openapi/sensedia-accounts-api-openapi.yml
- filename: sensedia-health-api-openapi.yml
  format: yaml
  label: Sensedia Health API
  slug: sensedia-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensedia/openapi/sensedia-health-api-openapi.yml
- filename: sensedia-sensedia-api-api-openapi.yml
  format: yaml
  label: Sensedia Sensedia API
  slug: sensedia-sensedia-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensedia/openapi/sensedia-sensedia-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sensedia.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: banco.com.br
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 10:53:39 2027 GMT
  host: www.sensedia.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 10 23:59:59 2027 GMT
  host: developers.sensedia.com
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
- host: api.banco.com.br
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sensedia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sensedia, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sensedia
provider_slug: sensedia
slug: sensedia-domain-security
source_filename: sensedia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sensedia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:53:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.sensedia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.banco.com.br\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sensedia.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: banco.com.br\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sensedia/security/sensedia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- API Management
- Integration
- Enterprise
- Artificial Intelligence
---
