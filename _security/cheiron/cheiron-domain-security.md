---
description: ''
domains:
- caa:
  - 0 issuewild "amazontrust.com"
  - 0 issue "godaddy.com"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: cheiron.bio
  spf: true
hosts:
- cert_expires: Feb 17 13:37:47 2027 GMT
  host: cheiron.bio
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cheiron Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cheiron, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cheiron
provider_slug: cheiron
slug: cheiron-domain-security
source_filename: cheiron-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cheiron.bio\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 13:37:47 2027 GMT\n  hsts: null\ndomains:\n- domain: cheiron.bio\n  dnssec: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cheiron/security/cheiron-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Biomedical Intelligence
- Pharmaceutical Intelligence
- Drug Discovery
- Clinical Research
- Regulatory Intelligence
- Medical Affairs
---
