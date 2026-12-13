---
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:it@sentinelone.com"
  - 0 issue "amazon.com"
  - 0 issue "cloudflare.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: sentinelone.com
  spf: true
hosts:
- cert_expires: Jan 31 13:18:14 2027 GMT
  host: www.sentinelone.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Observo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Observo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Observo
provider_slug: observo
slug: observo-domain-security
source_filename: observo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sentinelone.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:18:14 2027 GMT\n  hsts: null\ndomains:\n- domain: sentinelone.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:it@sentinelone.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"cloudflare.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/observo/security/observo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data Pipeline
- Observability
- Security
- Telemetry
- SIEM
- OCSF
- Artificial Intelligence
- Acquired
---
