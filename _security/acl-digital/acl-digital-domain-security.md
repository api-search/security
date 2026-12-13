---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: acldigital.com
  spf: true
hosts:
- cert_expires: Jan 27 04:09:29 2027 GMT
  host: www.acldigital.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ACL Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ACL Digital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ACL Digital
provider_slug: acl-digital
slug: acl-digital-domain-security
source_filename: acl-digital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acldigital.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 04:09:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acldigital.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acl-digital/security/acl-digital-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Digital Transformation
- Engineering
- Cloud
---
