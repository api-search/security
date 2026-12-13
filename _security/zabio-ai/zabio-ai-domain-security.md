---
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:postmaster@zabio.ai"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: zabio.ai
  spf: true
hosts:
- cert_expires: Feb 11 02:03:57 2027 GMT
  host: zabio.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zabio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zabio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Zabio
provider_slug: zabio-ai
slug: zabio-ai-domain-security
source_filename: zabio-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zabio.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:03:57 2027 GMT\n  hsts: false\ndomains:\n- domain: zabio.ai\n  dnssec: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:postmaster@zabio.ai\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zabio-ai/security/zabio-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- LLM
- Artificial Intelligence
- Routing
- Cost Optimization
- Multi-Modal
---
