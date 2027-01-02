---
api_specs:
- filename: doctave-deployments-api-openapi.yml
  format: yaml
  label: Doctave Deployments API
  slug: doctave-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doctave/openapi/doctave-deployments-api-openapi.yml
- filename: doctave-pages-api-openapi.yml
  format: yaml
  label: Doctave Pages API
  slug: doctave-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doctave/openapi/doctave-pages-api-openapi.yml
- filename: doctave-search-api-openapi.yml
  format: yaml
  label: Doctave Search API
  slug: doctave-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doctave/openapi/doctave-search-api-openapi.yml
- filename: doctave-sites-api-openapi.yml
  format: yaml
  label: Doctave Sites API
  slug: doctave-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doctave/openapi/doctave-sites-api-openapi.yml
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
  domain: doctave.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 16:15:21 2027 GMT
  host: www.doctave.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.doctave.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Doctave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doctave, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Doctave
provider_slug: doctave
slug: doctave-domain-security
source_filename: doctave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.doctave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:15:21 2027 GMT\n  hsts: false\n- host: api.doctave.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: doctave.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doctave/security/doctave-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Documentation
- OpenAPI
- Platform
- Portal
---
