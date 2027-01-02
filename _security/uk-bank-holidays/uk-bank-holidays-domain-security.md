---
description: ''
domains:
- bimi: false
  caa:
  - www-cdn.production.govuk.service.gov.uk.
  - www-gov-uk.map.fastly.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: www.gov.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun  8 09:51:10 2027 GMT
  host: www.gov.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UK Bank Holidays Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UK Bank Holidays, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: UK Bank Holidays
provider_slug: uk-bank-holidays
slug: uk-bank-holidays-domain-security
source_filename: uk-bank-holidays-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 09:51:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: www.gov.uk\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - www-cdn.production.govuk.service.gov.uk.\n  - www-gov-uk.map.fastly.net.\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uk-bank-holidays/security/uk-bank-holidays-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Calendar
- Public APIs
---
