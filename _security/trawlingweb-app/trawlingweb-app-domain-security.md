---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: trawlingweb.app
  spf: true
hosts:
- cert_expires: Jan 27 08:03:23 2027 GMT
  host: feedscale.trawlingweb.app
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- host: api.feedscale.trawlingweb.app
  https: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FeedScale (TrawlingWeb) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FeedScale (TrawlingWeb), probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FeedScale (TrawlingWeb)
provider_slug: trawlingweb-app
slug: trawlingweb-app-domain-security
source_filename: trawlingweb-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedscale.trawlingweb.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 08:03:23 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.feedscale.trawlingweb.app\n  https: false\ndomains:\n- domain: trawlingweb.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trawlingweb-app/security/trawlingweb-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data API
- Public Data
- Sentiment Analysis
- B2B
- Analytics
- REST API
---
