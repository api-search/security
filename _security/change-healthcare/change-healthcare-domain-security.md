---
api_specs:
- filename: overview
  format: yaml
  label: Change Healthcare Medical Network API
  slug: change-healthcare-api
  spec_type: Postman
  url: https://www.postman.com/changehealthcare-cdp-dev/workspace/change-healthcare-medical-network-apis/overview
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: changehealthcare.com
  spf: true
- caa:
  - 0 issuemail "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: true
  domain: optum.com
  spf: true
hosts:
- cert_expires: May 16 23:59:59 2027 GMT
  host: www.changehealthcare.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 26 05:50:59 2027 GMT
  host: developers.changehealthcare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  3 07:02:29 2027 GMT
  host: apigw.optum.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Change Healthcare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Change Healthcare, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Change Healthcare
provider_slug: change-healthcare
slug: change-healthcare-domain-security
source_filename: change-healthcare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.changehealthcare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developers.changehealthcare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 05:50:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apigw.optum.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:02:29 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: changehealthcare.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: optum.com\n  dnssec: true\n  caa:\n  - 0 issuemail \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/change-healthcare/security/change-healthcare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- Technology
- Analytics
- EDI
- Claims
- Eligibility
- Clearinghouse
- Revenue Cycle Management
- Prior Authorization
---
