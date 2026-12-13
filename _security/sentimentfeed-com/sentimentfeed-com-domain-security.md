---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: sentimentfeed.com
  spf: true
hosts:
- cert_expires: Jan 21 22:18:27 2027 GMT
  host: sentimentfeed.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SentimentFeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SentimentFeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SentimentFeed
provider_slug: sentimentfeed-com
slug: sentimentfeed-com-domain-security
source_filename: sentimentfeed-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sentimentfeed.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:18:27 2027 GMT\n  hsts: false\ndomains:\n- domain: sentimentfeed.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentimentfeed-com/security/sentimentfeed-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Finance
- Stock Market
- Sentiment Analysis
- Data
---
