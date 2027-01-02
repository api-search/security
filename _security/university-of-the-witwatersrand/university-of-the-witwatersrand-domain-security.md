---
api_specs:
- filename: university-of-the-witwatersrand-root-api-openapi.yml
  format: yaml
  label: WIReDSpace DSpace REST Root API
  slug: university-of-the-witwatersrand-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-the-witwatersrand/openapi/university-of-the-witwatersrand-root-api-openapi.yml
- filename: university-of-the-witwatersrand-communities-api-openapi.yml
  format: yaml
  label: WIReDSpace DSpace REST Communities API
  slug: university-of-the-witwatersrand-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-the-witwatersrand/openapi/university-of-the-witwatersrand-communities-api-openapi.yml
- filename: university-of-the-witwatersrand-collections-api-openapi.yml
  format: yaml
  label: WIReDSpace DSpace REST Collections API
  slug: university-of-the-witwatersrand-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-the-witwatersrand/openapi/university-of-the-witwatersrand-collections-api-openapi.yml
- filename: university-of-the-witwatersrand-items-api-openapi.yml
  format: yaml
  label: WIReDSpace DSpace REST Items API
  slug: university-of-the-witwatersrand-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-the-witwatersrand/openapi/university-of-the-witwatersrand-items-api-openapi.yml
- filename: university-of-the-witwatersrand-discovery-api-openapi.yml
  format: yaml
  label: WIReDSpace DSpace REST Discovery API
  slug: university-of-the-witwatersrand-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-the-witwatersrand/openapi/university-of-the-witwatersrand-discovery-api-openapi.yml
- filename: university-of-the-witwatersrand-request-api-openapi.yml
  format: yaml
  label: WIReDSpace OAI-PMH Interface
  slug: university-of-the-witwatersrand-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-the-witwatersrand/openapi/university-of-the-witwatersrand-request-api-openapi.yml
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
  domain: wits.ac.za
  mta_sts: true
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb 13 12:46:08 2027 GMT
  host: www.wits.ac.za
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  6 23:46:19 2027 GMT
  host: wiredspace.wits.ac.za
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May  7 23:59:59 2027 GMT
  host: opendata.wits.ac.za
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of the Witwatersrand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of the Witwatersrand, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: University of the Witwatersrand
provider_slug: university-of-the-witwatersrand
slug: university-of-the-witwatersrand-domain-security
source_filename: university-of-the-witwatersrand-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wits.ac.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 13 12:46:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: wiredspace.wits.ac.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  6 23:46:19 2027 GMT\n  hsts: false\n- host: opendata.wits.ac.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wits.ac.za\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-the-witwatersrand/security/university-of-the-witwatersrand-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- South Africa
- Africa
- Institutional Repository
- Research Data
- Open Access
- Identity Federation
- OAI-PMH
- DSpace
---
