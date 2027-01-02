---
api_specs:
- filename: everyonesocial-endpoints-content-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Content API
  slug: everyonesocial-endpoints-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-content-api-openapi.yml
- filename: everyonesocial-endpoints-disclosure-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Disclosure API
  slug: everyonesocial-endpoints-disclosure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-disclosure-api-openapi.yml
- filename: everyonesocial-endpoints-group-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - Group API
  slug: everyonesocial-endpoints-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-group-api-openapi.yml
- filename: everyonesocial-endpoints-sharestat-api-openapi.yml
  format: yaml
  label: EveryoneSocial Endpoints - ShareStat API
  slug: everyonesocial-endpoints-sharestat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-endpoints-sharestat-api-openapi.yml
- filename: everyonesocial-publish-content-process-api-openapi.yml
  format: yaml
  label: EveryoneSocial Publish Content Process API
  slug: everyonesocial-publish-content-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyonesocial/openapi/everyonesocial-publish-content-process-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: everyonesocial.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: everyonesocial.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 00:51:20 2027 GMT
  host: everyonesocial.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 18:00:06 2027 GMT
  host: developers.everyonesocial.com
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
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: api.everyonesocial.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EveryoneSocial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EveryoneSocial, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EveryoneSocial
provider_slug: everyonesocial
slug: everyonesocial-domain-security
source_filename: everyonesocial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: everyonesocial.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:51:20 2027 GMT\n  hsts: false\n- host: developers.everyonesocial.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:00:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.everyonesocial.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: everyonesocial.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: everyonesocial.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everyonesocial/security/everyonesocial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Employee Advocacy
- Marketing
- Software-as-a-Service
- Enterprise
---
