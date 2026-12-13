---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: healthifyme.com
  spf: true
hosts:
- cert_expires: Jan  5 10:55:36 2027 GMT
  host: www.healthifyme.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HealthifyMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HealthifyMe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: HealthifyMe
provider_slug: healthifyme
slug: healthifyme-domain-security
source_filename: healthifyme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.healthifyme.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 10:55:36 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: healthifyme.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthifyme/security/healthifyme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Nutrition
- Health
- Artificial Intelligence
- Fitness
- Lifestyle
---
