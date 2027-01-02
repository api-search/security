---
api_specs:
- filename: ptc-codebeamer-api-openapi.yml
  format: yaml
  label: Codebeamer Swagger V3 REST API
  slug: codebeamer-swagger-v3-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptc/openapi/ptc-codebeamer-api-openapi.yml
- filename: API_catalog.html
  format: yaml
  label: Windchill REST Services
  slug: windchill-rest-services
  spec_type: OpenAPI
  url: https://support.ptc.com/help/windchill_rest_services/r1.6/en/windchill_rest_services/API_catalog.html
- filename: index.html
  format: yaml
  label: Arena PLM REST API
  slug: arena-plm-rest-api
  spec_type: OpenAPI
  url: https://api.arenasolutions.com/v1/swagger-ui/index.html
description: ''
domains:
- bimi: false
  caa:
  - 128 issuewild "globalsign.com"
  - 128 issuewild "amazon.com"
  - 128 issue "amazon.com"
  - 128 issue "digicert.com"
  - 128 issue "globalsign.com"
  - 128 issuewild "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ptc.com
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
  - globalsign
  - google
  - microsoft
  - miro
  - postman
  - stripe
  - webex
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: codebeamer.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: www.ptc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 00:36:03 2027 GMT
  host: codebeamer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 18 13:42:17 2027 GMT
  host: api.arenasolutions.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PTC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PTC, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PTC
provider_slug: ptc
slug: ptc-domain-security
source_filename: ptc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ptc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: null\n- host: codebeamer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:36:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.arenasolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 13:42:17 2027 GMT\n  hsts: null\ndomains:\n- domain: ptc.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"globalsign.com\"\n  - 128 issuewild \"amazon.com\"\n  - 128 issue \"amazon.com\"\n  - 128 issue \"digicert.com\"\n  - 128 issue \"globalsign.com\"\n  - 128 issuewild \"identrust.com\"\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - postman\n  - stripe\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: codebeamer.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ptc/security/ptc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Industrial IoT
- PLM
- Augmented Reality
- Field Service Management
- Manufacturing
- CAD
- Digital Transformation
- Industrial
---
