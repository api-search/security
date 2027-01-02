---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: lightmatter.com
  spf: true
hosts:
- cert_expires: Mar  6 05:46:39 2027 GMT
  host: lightmatter.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lightmatter Co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightmatter Co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Lightmatter Co
provider_slug: lightmatter-co
slug: lightmatter-co-domain-security
source_filename: lightmatter-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lightmatter.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 05:46:39 2027 GMT\n  hsts: false\ndomains:\n- domain: lightmatter.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightmatter-co/security/lightmatter-co-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Photonics
- Artificial Intelligence
- Compute
- Startups
---
