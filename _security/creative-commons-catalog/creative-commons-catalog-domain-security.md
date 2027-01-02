---
api_specs:
- filename: creative-commons-catalog-openapi-generated.yml
  format: yaml
  label: Creative Commons Catalog API
  slug: creative-commons-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creative-commons-catalog/openapi/_ae-authored/creative-commons-catalog-openapi-generated.yml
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
  domain: creativecommons.engineering
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 11:55:22 2027 GMT
  host: api.creativecommons.engineering
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Creative Commons Catalog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Creative Commons Catalog, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Creative Commons Catalog
provider_slug: creative-commons-catalog
slug: creative-commons-catalog-domain-security
source_filename: creative-commons-catalog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.creativecommons.engineering\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 11:55:22 2027 GMT\n  hsts: false\ndomains:\n- domain: creativecommons.engineering\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creative-commons-catalog/security/creative-commons-catalog-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Open Source Projects
- Public APIs
- Media Search
- Open Data
- Creative Commons
- Digital Commons
- Audio
---
