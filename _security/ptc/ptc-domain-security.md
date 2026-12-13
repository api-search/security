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
- caa:
  - 128 issuewild "amazon.com"
  - 128 issuewild "digicert.com"
  - 128 issuewild "letsencrypt.org"
  - 128 issuewild "quovadisglobal.com"
  - 128 issuewild "globalsign.com"
  - 128 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: ptc.com
  spf: true
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  - 0 issue "sectigo.com"
  - 0 issue "identrust.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: arenasolutions.com
  spf: true
hosts:
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: www.ptc.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 18 13:42:17 2027 GMT
  host: api.arenasolutions.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: cloudreco.vuforia.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PTC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PTC, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PTC
provider_slug: ptc
slug: ptc-domain-security
source_filename: ptc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ptc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: null\n- host: api.arenasolutions.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 13:42:17 2027 GMT\n  hsts: null\n- host: cloudreco.vuforia.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ptc.com\n  dnssec: false\n  caa:\n  - 128 issuewild \"amazon.com\"\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"letsencrypt.org\"\n  - 128 issuewild \"quovadisglobal.com\"\n  - 128 issuewild \"globalsign.com\"\n  - 128 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n- domain: arenasolutions.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild\
  \ \";\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"identrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ptc/security/ptc-domain-security.yml
summary_line: TLSv1.3 · DMARC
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
