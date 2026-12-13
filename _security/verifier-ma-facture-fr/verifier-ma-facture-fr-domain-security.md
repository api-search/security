---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: verifier-ma-facture.fr
  spf: true
hosts:
- cert_expires: Jan 14 17:11:46 2027 GMT
  host: verifier-ma-facture.fr
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vérifier ma facture Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vérifier ma facture, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vérifier ma facture
provider_slug: verifier-ma-facture-fr
slug: verifier-ma-facture-fr-domain-security
source_filename: verifier-ma-facture-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifier-ma-facture.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 17:11:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: verifier-ma-facture.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifier-ma-facture-fr/security/verifier-ma-facture-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Invoicing
- Factur-X
- Compliance
- French
---
