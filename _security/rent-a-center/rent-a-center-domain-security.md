---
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
  domain: rentacenter.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - twilio
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acima.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar 10 16:07:55 2027 GMT
  host: www.rentacenter.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 30 03:48:27 2026 GMT
  host: www.acima.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: epay.rentacenter.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rent-A-Center Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rent-A-Center, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rent-A-Center
provider_slug: rent-a-center
slug: rent-a-center-domain-security
source_filename: rent-a-center-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rentacenter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 16:07:55 2027 GMT\n  hsts: null\n- host: www.acima.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 03:48:27 2026 GMT\n  hsts: null\n- host: epay.rentacenter.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rentacenter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: acima.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rent-a-center/security/rent-a-center-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Retail
- Lease-to-Own
- Consumer Finance
- Electronics
- Furniture
- Fortune 1000
---
