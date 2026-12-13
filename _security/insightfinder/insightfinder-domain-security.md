---
api_specs:
- filename: insightfinder-openapi-generated.yml
  format: yaml
  label: InsightFinder API
  slug: insightfinder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightfinder/openapi/_ae-authored/insightfinder-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: insightfinder.com
  spf: true
hosts:
- cert_expires: Feb  4 11:26:11 2027 GMT
  host: insightfinder.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: InsightFinder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InsightFinder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: InsightFinder
provider_slug: insightfinder
slug: insightfinder-domain-security
source_filename: insightfinder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insightfinder.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:26:11 2027 GMT\n  hsts: false\ndomains:\n- domain: insightfinder.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insightfinder/security/insightfinder-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- SRE
- Monitoring
- Anomaly Detection
- Reliability
---
