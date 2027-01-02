---
description: ''
domains:
- caa:
  - 0 issue "starfieldtech.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: medeanalytics.com
  spf: true
hosts:
- cert_expires: May 18 21:46:51 2027 GMT
  host: medeanalytics.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MedeAnalytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MedeAnalytics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MedeAnalytics
provider_slug: medeanalytics
slug: medeanalytics-domain-security
source_filename: medeanalytics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: medeanalytics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 21:46:51 2027 GMT\n  hsts: false\ndomains:\n- domain: medeanalytics.com\n  dnssec: true\n  caa:\n  - 0 issue \"starfieldtech.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medeanalytics/security/medeanalytics-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Data Analytics
- Artificial Intelligence
- Health Tech
- Platform
---
