---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:helpdesk@nice.healthcare"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nice.healthcare
  spf: true
hosts:
- cert_expires: Jan 20 18:49:45 2027 GMT
  host: www.nice.healthcare
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nice Healthcare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nice Healthcare, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nice Healthcare
provider_slug: nice-healthcare
slug: nice-healthcare-domain-security
source_filename: nice-healthcare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nice.healthcare\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:49:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: nice.healthcare\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:helpdesk@nice.healthcare\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nice-healthcare/security/nice-healthcare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Platform
- Patient Services
- Pharmacy
- Health Plans
---
