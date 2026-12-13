---
description: ''
domains:
- caa:
  - 0 issue "cea.fr"
  - 0 issuewild "harica.gr"
  - 0 issue "sectigo.com"
  - 0 issue "harica.gr"
  - 0 iodef "mailto:security@cea.fr"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: cea.fr
  spf: true
hosts:
- cert_expires: Feb 20 08:40:37 2027 GMT
  host: cea.fr
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CEA (French Alternative Energies and Atomic Energy Commission) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CEA (French Alternative Energies and Atomic Energy Commission), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CEA (French Alternative Energies and Atomic Energy Commission)
provider_slug: cea
slug: cea-domain-security
source_filename: cea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cea.fr\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 20 08:40:37 2027 GMT\n  hsts: false\ndomains:\n- domain: cea.fr\n  dnssec: false\n  caa:\n  - 0 issue \"cea.fr\"\n  - 0 issuewild \"harica.gr\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"harica.gr\"\n  - 0 iodef \"mailto:security@cea.fr\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cea/security/cea-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Research
- Energy
- Nuclear
- Government
- France
---
