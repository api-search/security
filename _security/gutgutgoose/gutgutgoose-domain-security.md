---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: gutgutgoose.com
  spf: true
hosts:
- cert_expires: Mar 14 04:54:23 2027 GMT
  host: gutgutgoose.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GutGutGoose Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GutGutGoose, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GutGutGoose
provider_slug: gutgutgoose
slug: gutgutgoose-domain-security
source_filename: gutgutgoose-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gutgutgoose.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 04:54:23 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: gutgutgoose.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gutgutgoose/security/gutgutgoose-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Probiotics
- Gut Microbiome
- Personalized Nutrition
- Consumer Health
- Y Combinator
---
