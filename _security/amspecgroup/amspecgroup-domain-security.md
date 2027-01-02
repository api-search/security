---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: amspecgroup.com
  spf: true
hosts:
- cert_expires: Jan 20 22:00:02 2027 GMT
  host: amspecgroup.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AmSpec Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AmSpec Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AmSpec Group
provider_slug: amspecgroup
slug: amspecgroup-domain-security
source_filename: amspecgroup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amspecgroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 22:00:02 2027 GMT\n  hsts: false\ndomains:\n- domain: amspecgroup.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amspecgroup/security/amspecgroup-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Testing
- Inspection
- Certification
- Laboratory Testing
- Energy
- Agriculture
- Sustainability
---
