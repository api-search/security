---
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
  domain: prestigeconsumerhealthcare.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 06:51:24 2027 GMT
  host: www.prestigeconsumerhealthcare.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 07:04:38 2027 GMT
  host: developer.prestigeconsumerhealthcare.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 07:04:38 2027 GMT
  host: api.prestigeconsumerhealthcare.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prestige Consumer Healthcare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prestige Consumer Healthcare, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Prestige Consumer Healthcare
provider_slug: prestige-consumer-healthcare
slug: prestige-consumer-healthcare-domain-security
source_filename: prestige-consumer-healthcare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prestigeconsumerhealthcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:51:24 2027 GMT\n  hsts: null\n- host: developer.prestigeconsumerhealthcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 07:04:38 2027 GMT\n  hsts: null\n- host: api.prestigeconsumerhealthcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 07:04:38 2027 GMT\n  hsts: null\ndomains:\n- domain: prestigeconsumerhealthcare.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prestige-consumer-healthcare/security/prestige-consumer-healthcare-domain-security.yml
summary_line: TLSv1.3
tags:
- Consumer Healthcare
- OTC
---
