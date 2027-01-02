---
api_specs:
- filename: getappniche-com-openapi-generated.yml
  format: yaml
  label: GetAppNiche API
  slug: getappniche-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getappniche-com/openapi/_ae-authored/getappniche-com-openapi-generated.yml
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
  domain: getappniche.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar 16 00:07:00 2027 GMT
  host: getappniche.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 00:06:52 2027 GMT
  host: api.getappniche.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GetAppNiche Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetAppNiche, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GetAppNiche
provider_slug: getappniche-com
slug: getappniche-com-domain-security
source_filename: getappniche-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getappniche.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 00:07:00 2027 GMT\n  hsts: false\n- host: api.getappniche.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 00:06:52 2027 GMT\n  hsts: null\ndomains:\n- domain: getappniche.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getappniche-com/security/getappniche-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- App Intelligence
- Market Research
- Mobile App
- ASO
- Data Analytics
---
