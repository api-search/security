---
description: ''
domains:
- caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: getcourse.ru
  spf: true
hosts:
- cert_expires: Dec 12 07:38:17 2026 GMT
  host: getcourse.ru
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GetCourse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetCourse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GetCourse
provider_slug: getcourse
slug: getcourse-domain-security
source_filename: getcourse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getcourse.ru\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 12 07:38:17 2026 GMT\n  hsts: false\ndomains:\n- domain: getcourse.ru\n  dnssec: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getcourse/security/getcourse-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- LMS
- CRM
---
