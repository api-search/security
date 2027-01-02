---
api_specs:
- filename: infakt-openapi-generated.yml
  format: yaml
  label: inFakt API
  slug: infakt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infakt/openapi/_ae-authored/infakt-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "elektronicznypodpis.pl"
  - 0 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: infakt.pl
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - globalsign
  - google
  - postman
hosts:
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: www.infakt.pl
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 08:14:30 2027 GMT
  host: docs.infakt.pl
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.infakt.pl
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: inFakt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for inFakt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: inFakt
provider_slug: infakt
slug: infakt-domain-security
source_filename: infakt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infakt.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.infakt.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 08:14:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.infakt.pl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: infakt.pl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"elektronicznypodpis.pl\"\n  - 0 issuewild \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - amazon-ses\n  - globalsign\n  - google\n  - postman\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infakt/security/infakt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Accounting
- Invoicing
- Fintech
- Bookkeeping
- E-Invoicing
- KSeF
- Tax
- Poland
- Small Business
---
