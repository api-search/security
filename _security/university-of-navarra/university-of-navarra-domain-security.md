---
api_specs:
- filename: university-of-navarra-harvesting-api-openapi.yml
  format: yaml
  label: University of Navarra Harvesting API
  slug: university-of-navarra-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-navarra/openapi/university-of-navarra-harvesting-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: unav.edu
  spf: true
- caa:
  - 0 issue "harica.gr"
  - 0 issue "accv.es"
  - 0 issue "fnmt.es"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:caa@rediris.es"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: rediris.es
  spf: true
hosts:
- cert_expires: Feb  8 13:53:24 2027 GMT
  host: en.unav.edu
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  5 12:23:46 2027 GMT
  host: www.rediris.es
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  8 10:02:33 2027 GMT
  host: technical.edugain.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Navarra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Navarra, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of Navarra
provider_slug: university-of-navarra
slug: university-of-navarra-domain-security
source_filename: university-of-navarra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.unav.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:53:24 2027 GMT\n  hsts: false\n- host: www.rediris.es\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:23:46 2027 GMT\n  hsts: false\n- host: technical.edugain.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:02:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unav.edu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: rediris.es\n  dnssec: true\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issue \"accv.es\"\n  - 0 issue \"fnmt.es\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:caa@rediris.es\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-navarra/security/university-of-navarra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Spain
- Private Research University
- Open Access
- Institutional Repository
- Scholarly Publishing
- OAI-PMH
- Identity Federation
- Library
---
