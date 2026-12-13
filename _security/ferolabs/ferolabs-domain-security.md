---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@ferolabs.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: ferolabs.com
  spf: true
hosts:
- cert_expires: Feb 26 08:54:53 2027 GMT
  host: www.ferolabs.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fero Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fero Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fero Labs
provider_slug: ferolabs
slug: ferolabs-domain-security
source_filename: ferolabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ferolabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 08:54:53 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: ferolabs.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@ferolabs.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ferolabs/security/ferolabs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Industrial
- Sustainability
- Manufacturing
- Analytics
---
