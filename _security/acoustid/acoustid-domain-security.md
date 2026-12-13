---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: acoustid.org
  spf: true
hosts:
- cert_expires: Feb 13 15:36:35 2027 GMT
  host: acoustid.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 13 15:36:35 2027 GMT
  host: api.acoustid.org
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AcoustID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AcoustID, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AcoustID
provider_slug: acoustid
slug: acoustid-domain-security
source_filename: acoustid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acoustid.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:36:35 2027 GMT\n  hsts: false\n- host: api.acoustid.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:36:35 2027 GMT\n  hsts: null\ndomains:\n- domain: acoustid.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acoustid/security/acoustid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Audio
- Fingerprinting
- Music
- MusicBrainz
- Open Source
- Identification
---
