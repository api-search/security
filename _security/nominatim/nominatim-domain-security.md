---
api_specs:
- filename: nominatim-deletable-api-openapi.yml
  format: yaml
  label: Nominatim Deletable API
  slug: nominatim-deletable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-deletable-api-openapi.yml
- filename: nominatim-details-api-openapi.yml
  format: yaml
  label: Nominatim Details API
  slug: nominatim-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-details-api-openapi.yml
- filename: nominatim-lookup-api-openapi.yml
  format: yaml
  label: Nominatim Lookup API
  slug: nominatim-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-lookup-api-openapi.yml
- filename: nominatim-polygons-api-openapi.yml
  format: yaml
  label: Nominatim Polygons API
  slug: nominatim-polygons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-polygons-api-openapi.yml
- filename: nominatim-reverse-api-openapi.yml
  format: yaml
  label: Nominatim Reverse API
  slug: nominatim-reverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-reverse-api-openapi.yml
- filename: nominatim-search-api-openapi.yml
  format: yaml
  label: Nominatim Search API
  slug: nominatim-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-search-api-openapi.yml
- filename: nominatim-status-api-openapi.yml
  format: yaml
  label: Nominatim Status API
  slug: nominatim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nominatim.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: openstreetmap.org
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - facebook
hosts:
- cert_expires: Feb 25 03:47:33 2027 GMT
  host: nominatim.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  6 03:58:42 2027 GMT
  host: nominatim.openstreetmap.org
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nominatim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nominatim, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nominatim
provider_slug: nominatim
slug: nominatim-domain-security
source_filename: nominatim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nominatim.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 25 03:47:33 2027 GMT\n  hsts: false\n- host: nominatim.openstreetmap.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 03:58:42 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: nominatim.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openstreetmap.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"\
  digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nominatim/security/nominatim-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Geocoding
- OpenStreetMap
- Maps
- Location Services
- Open Source
- Public APIs
---
