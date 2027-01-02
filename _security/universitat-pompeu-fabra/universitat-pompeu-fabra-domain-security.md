---
description: ''
domains:
- caa:
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "harica.gr"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: upf.edu
  spf: true
hosts:
- cert_expires: Feb 16 09:39:37 2027 GMT
  host: www.upf.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 16 12:32:24 2027 GMT
  host: repositori.upf.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 16 12:32:35 2027 GMT
  host: repositori-api.upf.edu
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Universitat Pompeu Fabra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Universitat Pompeu Fabra, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Universitat Pompeu Fabra
provider_slug: universitat-pompeu-fabra
slug: universitat-pompeu-fabra-domain-security
source_filename: universitat-pompeu-fabra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upf.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:39:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: repositori.upf.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 12:32:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: repositori-api.upf.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 12:32:35 2027 GMT\n  hsts: null\ndomains:\n- domain: upf.edu\n  dnssec: true\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"harica.gr\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/universitat-pompeu-fabra/security/universitat-pompeu-fabra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Public Research University
- Spain
- Catalonia
- Barcelona
- Institutional Repository
- Research Data
- Identity Federation
- OAI-PMH
- DSpace
- Shibboleth
- Crossref
---
