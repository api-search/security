---
api_specs:
- filename: idosotthonmerleg-hu-cities-api-openapi.yml
  format: yaml
  label: IdősotthonMérleg Cities API
  slug: idosotthonmerleg-hu-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idosotthonmerleg-hu/openapi/idosotthonmerleg-hu-cities-api-openapi.yml
- filename: idosotthonmerleg-hu-cities-json-api-openapi.yml
  format: yaml
  label: IdősotthonMérleg Cities.json API
  slug: idosotthonmerleg-hu-cities-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idosotthonmerleg-hu/openapi/idosotthonmerleg-hu-cities-json-api-openapi.yml
- filename: idosotthonmerleg-hu-homes-api-openapi.yml
  format: yaml
  label: IdősotthonMérleg Homes API
  slug: idosotthonmerleg-hu-homes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idosotthonmerleg-hu/openapi/idosotthonmerleg-hu-homes-api-openapi.yml
- filename: idosotthonmerleg-hu-homes-json-api-openapi.yml
  format: yaml
  label: IdősotthonMérleg Homes.json API
  slug: idosotthonmerleg-hu-homes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idosotthonmerleg-hu/openapi/idosotthonmerleg-hu-homes-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: idosotthonmerleg.hu
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 11:23:16 2027 GMT
  host: idosotthonmerleg.hu
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IdősotthonMérleg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IdősotthonMérleg, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: IdősotthonMérleg
provider_slug: idosotthonmerleg-hu
slug: idosotthonmerleg-hu-domain-security
source_filename: idosotthonmerleg-hu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: idosotthonmerleg.hu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:23:16 2027 GMT\n  hsts: false\ndomains:\n- domain: idosotthonmerleg.hu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/idosotthonmerleg-hu/security/idosotthonmerleg-hu-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Data
- Healthcare
- Hungary
- Elderly
---
