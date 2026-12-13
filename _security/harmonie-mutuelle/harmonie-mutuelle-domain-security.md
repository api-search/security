---
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: harmonie-mutuelle.fr
  spf: true
hosts:
- cert_expires: Jan  4 11:14:41 2027 GMT
  host: harmonie-mutuelle.fr
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Harmonie Mutuelle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harmonie Mutuelle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Harmonie Mutuelle
provider_slug: harmonie-mutuelle
slug: harmonie-mutuelle-domain-security
source_filename: harmonie-mutuelle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: harmonie-mutuelle.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 11:14:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: harmonie-mutuelle.fr\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harmonie-mutuelle/security/harmonie-mutuelle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Health Insurance
- Mutual Insurance
- France
- Retirement
- Savings
---
