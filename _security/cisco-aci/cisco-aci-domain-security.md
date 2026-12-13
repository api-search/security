---
description: ''
domains:
- caa:
  - 128 issuewild "digicert.com"
  - 128 issuewild "identrust.com"
  - 0 issue "identrust.com"
  - 128 issuewild "ssl.com"
  - 0 issue "globalsign.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: cisco.com
  spf: true
hosts:
- cert_expires: May 20 20:22:31 2027 GMT
  host: www.cisco.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May 22 03:13:44 2027 GMT
  host: developer.cisco.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cisco ACI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco ACI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco ACI
provider_slug: cisco-aci
slug: cisco-aci-domain-security
source_filename: cisco-aci-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cisco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 20:22:31 2027 GMT\n  hsts: null\n- host: developer.cisco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 03:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: cisco.com\n  dnssec: false\n  caa:\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"identrust.com\"\n  - 0 issue \"identrust.com\"\n  - 128 issuewild \"ssl.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-aci/security/cisco-aci-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SDN
- Data Center
- Networking
- Fabric
- Automation
- Enterprise
- Network Automation
- Infrastructure
- Controller
- REST API
---
