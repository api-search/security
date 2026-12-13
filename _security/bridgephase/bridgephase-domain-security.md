---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: bridgephase.com
  spf: true
hosts:
- cert_expires: Jun  5 10:00:04 2027 GMT
  host: bridgephase.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BridgePhase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BridgePhase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BridgePhase
provider_slug: bridgephase
slug: bridgephase-domain-security
source_filename: bridgephase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bridgephase.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 10:00:04 2027 GMT\n  hsts: false\ndomains:\n- domain: bridgephase.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bridgephase/security/bridgephase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Technology
- Government
- Security
- Artificial Intelligence
- Cloud
---
