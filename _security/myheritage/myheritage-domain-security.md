---
description: ''
domains:
- caa:
  - 0 issue "www.digicert.com"
  - 0 issuewild "www.digicert.com"
  - 10 issue "globalsign.com"
  - 10 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: myheritage.com
  spf: true
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.myheritage.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MyHeritage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyHeritage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MyHeritage
provider_slug: myheritage
slug: myheritage-domain-security
source_filename: myheritage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.myheritage.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: myheritage.com\n  dnssec: false\n  caa:\n  - 0 issue \"www.digicert.com\"\n  - 0 issuewild \"www.digicert.com\"\n  - 10 issue \"globalsign.com\"\n  - 10 issuewild \"globalsign.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myheritage/security/myheritage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Genealogy
- DNA
- Family Tree
- Ancestry
- Historical Records
- Photos
---
