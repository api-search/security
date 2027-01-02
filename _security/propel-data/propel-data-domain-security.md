---
api_specs:
- filename: propel-data-oauth2-api-openapi.yml
  format: yaml
  label: Propel O Auth2 API
  slug: propel-data-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propel-data/openapi/propel-data-oauth2-api-openapi.yml
- filename: propel-data-graph-ql-api-openapi.yml
  format: yaml
  label: Propel Graph QL API
  slug: propel-data-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propel-data/openapi/propel-data-graph-ql-api-openapi.yml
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
  domain: propeldata.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Dec 22 14:42:25 2026 GMT
  host: www.propeldata.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.us-east-2.propeldata.com
  https: false
  https_record:
    present: false
- host: auth.us-east-2.propeldata.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Propel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Propel, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Propel
provider_slug: propel-data
slug: propel-data-domain-security
source_filename: propel-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.propeldata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 22 14:42:25 2026 GMT\n  hsts: false\n- host: api.us-east-2.propeldata.com\n  https_record:\n    present: false\n  https: false\n- host: auth.us-east-2.propeldata.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: propeldata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propel-data/security/propel-data-domain-security.yml
summary_line: TLSv1.3
tags:
- Analytics
- GraphQL
- Data Warehouse
- Metrics
- Customer-Facing Analytics
---
