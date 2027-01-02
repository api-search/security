---
api_specs:
- filename: uppsala-battledeaths-api-openapi.yml
  format: yaml
  label: Uppsala University BattleDeaths API
  slug: uppsala-battledeaths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uppsala/openapi/uppsala-battledeaths-api-openapi.yml
- filename: uppsala-dyadic-api-openapi.yml
  format: yaml
  label: Uppsala University Dyadic API
  slug: uppsala-dyadic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uppsala/openapi/uppsala-dyadic-api-openapi.yml
- filename: uppsala-gedevents-api-openapi.yml
  format: yaml
  label: Uppsala University GEDEvents API
  slug: uppsala-gedevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uppsala/openapi/uppsala-gedevents-api-openapi.yml
- filename: uppsala-nonstate-api-openapi.yml
  format: yaml
  label: Uppsala University NonState API
  slug: uppsala-nonstate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uppsala/openapi/uppsala-nonstate-api-openapi.yml
- filename: uppsala-onesided-api-openapi.yml
  format: yaml
  label: Uppsala University OneSided API
  slug: uppsala-onesided-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uppsala/openapi/uppsala-onesided-api-openapi.yml
- filename: uppsala-organizedviolencecy-api-openapi.yml
  format: yaml
  label: Uppsala University OrganizedViolenceCY API
  slug: uppsala-organizedviolencecy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uppsala/openapi/uppsala-organizedviolencecy-api-openapi.yml
- filename: uppsala-ucdpprioconflict-api-openapi.yml
  format: yaml
  label: Uppsala University UcdpPrioConflict API
  slug: uppsala-ucdpprioconflict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uppsala/openapi/uppsala-ucdpprioconflict-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: uu.se
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: diva-portal.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 18:09:33 2027 GMT
  host: www.uu.se
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 16:40:09 2027 GMT
  host: norseworld.nordiska.uu.se
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 04:22:09 2027 GMT
  host: uu.diva-portal.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Uppsala University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uppsala University, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Uppsala University
provider_slug: uppsala
slug: uppsala-domain-security
source_filename: uppsala-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uu.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 18:09:33 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: norseworld.nordiska.uu.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:40:09 2027 GMT\n  hsts: false\n- host: uu.diva-portal.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:22:09 2027 GMT\n  hsts: false\ndomains:\n- domain: uu.se\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: diva-portal.org\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uppsala/security/uppsala-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Sweden
- Public Research University
- Research Data
- Institutional Repository
- Identity Federation
- Research Computing
- Conflict Data
- Open Access
---
