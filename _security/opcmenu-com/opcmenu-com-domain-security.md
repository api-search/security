---
api_specs:
- filename: opcmenu-com-default-api-openapi.yml
  format: yaml
  label: 独行录 人才 API
  slug: opcmenu-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opcmenu-com/openapi/opcmenu-com-default-api-openapi.yml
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
  domain: opcmenu.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 19:10:13 2027 GMT
  host: opcmenu.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 19:10:13 2027 GMT
  host: api.opcmenu.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 独行录 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 独行录, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 独行录
provider_slug: opcmenu-com
slug: opcmenu-com-domain-security
source_filename: opcmenu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opcmenu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 19:10:13 2027 GMT\n  hsts: false\n- host: api.opcmenu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 19:10:13 2027 GMT\n  hsts: false\ndomains:\n- domain: opcmenu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opcmenu-com/security/opcmenu-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
