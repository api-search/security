---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "www.digicert.com"
  - 0 issuewild ";"
  - 0 iodef "mailto:CAA.Record.Status@nswlrs.com.au"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nswlrs.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: nswlrs.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: connect.nswlrs.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: online.nswlrs.com.au
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NSW Land Registry Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NSW Land Registry Services, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: NSW Land Registry Services
provider_slug: nsw-land-registry
slug: nsw-land-registry-domain-security
source_filename: nsw-land-registry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nswlrs.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: null\n- host: connect.nswlrs.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\n- host: online.nswlrs.com.au\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nswlrs.com.au\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"www.digicert.com\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:CAA.Record.Status@nswlrs.com.au\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nsw-land-registry/security/nsw-land-registry-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Real Estate
- Australia
- Land Registry
- Title
- Conveyancing
- Property Records
- Torrens Title
- E Conveyancing
- Government
- Geospatial
- PropTech
---
