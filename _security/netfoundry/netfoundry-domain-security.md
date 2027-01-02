---
description: ''
domains:
- caa:
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:support@netfoundry.io"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: netfoundry.io
  spf: true
hosts:
- cert_expires: Feb 18 04:36:27 2027 GMT
  host: netfoundry.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NetFoundry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NetFoundry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NetFoundry
provider_slug: netfoundry
slug: netfoundry-domain-security
source_filename: netfoundry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netfoundry.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:36:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: netfoundry.io\n  dnssec: false\n  caa:\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:support@netfoundry.io\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netfoundry/security/netfoundry-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Zero Trust
- Networking
- Cloud
- Security
---
