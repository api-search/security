---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: gouv.fr
  spf: true
hosts:
- cert_expires: Jan 11 13:47:21 2027 GMT
  host: ants.gouv.fr
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: France Titres (ANTS) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for France Titres (ANTS), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: France Titres (ANTS)
provider_slug: ants
slug: ants-domain-security
source_filename: ants-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ants.gouv.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 13:47:21 2027 GMT\n  hsts: false\ndomains:\n- domain: gouv.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ants/security/ants-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Government
- France
- Identity documents
- Vehicle Registration
- Public Sector
---
