---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: petco.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  3 10:16:46 2027 GMT
  host: www.petco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.petco.com
  https: false
  https_record:
    present: false
- host: api.petco.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Petco Animal Supplies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Petco Animal Supplies, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Petco Animal Supplies
provider_slug: petco
slug: petco-domain-security
source_filename: petco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.petco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 10:16:46 2027 GMT\n  hsts: null\n- host: developer.petco.com\n  https_record:\n    present: false\n  https: false\n- host: api.petco.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: petco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/petco/security/petco-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Pet Care
- Retail
- Veterinary
---
