---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: lacentrale.fr
  spf: true
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: lacentrale.fr
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Groupe La Centrale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Groupe La Centrale, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Groupe La Centrale
provider_slug: groupe-la-centrale
slug: groupe-la-centrale-domain-security
source_filename: groupe-la-centrale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lacentrale.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lacentrale.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/groupe-la-centrale/security/groupe-la-centrale-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Automotive
- Marketplace
- Classifieds
- Used Cars
- France
---
