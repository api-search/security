---
api_specs:
- filename: fitko-routing-api-openapi.yml
  format: yaml
  label: FIT-Connect Routing API
  slug: fit-connect-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-routing-api-openapi.yml
- filename: fitko-antwort-empfangen-api-openapi.yml
  format: yaml
  label: FITKO Antwort empfangen API
  slug: fitko-antwort-empfangen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-antwort-empfangen-api-openapi.yml
- filename: fitko-antwort-senden-api-openapi.yml
  format: yaml
  label: FITKO Antwort senden API
  slug: fitko-antwort-senden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-antwort-senden-api-openapi.yml
- filename: fitko-area-api-openapi.yml
  format: yaml
  label: FITKO Area API
  slug: fitko-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-area-api-openapi.yml
- filename: fitko-einreichungs-bermittlung-api-openapi.yml
  format: yaml
  label: FITKO Einreichungsübermittlung API
  slug: fitko-einreichungs-bermittlung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-einreichungs-bermittlung-api-openapi.yml
- filename: fitko-einreichungsempfang-api-openapi.yml
  format: yaml
  label: FITKO Einreichungsempfang API
  slug: fitko-einreichungsempfang-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-einreichungsempfang-api-openapi.yml
- filename: fitko-fachlich-api-openapi.yml
  format: yaml
  label: FITKO Fachlich API
  slug: fitko-fachlich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-fachlich-api-openapi.yml
- filename: fitko-search-api-openapi.yml
  format: yaml
  label: FITKO Search API
  slug: fitko-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-search-api-openapi.yml
- filename: fitko-technisch-api-openapi.yml
  format: yaml
  label: FITKO Technisch API
  slug: fitko-technisch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-technisch-api-openapi.yml
- filename: fitko-vorgangsverwaltung-api-openapi.yml
  format: yaml
  label: FITKO Vorgangsverwaltung API
  slug: fitko-vorgangsverwaltung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-vorgangsverwaltung-api-openapi.yml
- filename: fitko-webhooks-api-openapi.yml
  format: yaml
  label: FITKO Webhooks API
  slug: fitko-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fitko.de
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fitko.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 15 12:40:31 2027 GMT
  host: fitko.de
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 20:12:08 2027 GMT
  host: docs.fitko.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: routing-api-prod.fit-connect.fitko.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FITKO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FITKO, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FITKO
provider_slug: fitko
slug: fitko-domain-security
source_filename: fitko-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fitko.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 12:40:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: docs.fitko.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:12:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: routing-api-prod.fit-connect.fitko.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fitko.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - cisco\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: fitko.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fitko/security/fitko-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Public Sector
- E-Government
- Germany
- Digital Administration
- Interoperability
---
