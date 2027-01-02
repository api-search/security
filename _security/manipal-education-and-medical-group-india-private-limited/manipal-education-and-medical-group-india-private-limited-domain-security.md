---
description: ''
domains:
- caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: manipalgroup.com
  spf: true
hosts:
- cert_expires: Feb 18 22:53:18 2027 GMT
  host: manipalgroup.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Manipal Education And Medical Group India Private Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Manipal Education And Medical Group India Private Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Manipal Education And Medical Group India Private Limited
provider_slug: manipal-education-and-medical-group-india-private-limited
slug: manipal-education-and-medical-group-india-private-limited-domain-security
source_filename: manipal-education-and-medical-group-india-private-limited-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manipalgroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:53:18 2027 GMT\n  hsts: null\ndomains:\n- domain: manipalgroup.com\n  dnssec: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manipal-education-and-medical-group-india-private-limited/security/manipal-education-and-medical-group-india-private-limited-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
