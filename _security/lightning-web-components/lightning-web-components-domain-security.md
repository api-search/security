---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: lwc.dev
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: salesforce.com
  spf: true
hosts:
- cert_expires: Jan 22 04:07:16 2027 GMT
  host: lwc.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: developer.salesforce.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lightning Web Components Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightning Web Components, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Lightning Web Components
provider_slug: lightning-web-components
slug: lightning-web-components-domain-security
source_filename: lightning-web-components-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lwc.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:07:16 2027 GMT\n  hsts: false\n- host: developer.salesforce.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lwc.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n- domain: salesforce.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightning-web-components/security/lightning-web-components-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Frontend
- JavaScript
- Lightning Web Components
- Salesforce
- Web Components
- Custom Elements
- Shadow DOM
- Open Source
- UI Framework
- Component Library
---
