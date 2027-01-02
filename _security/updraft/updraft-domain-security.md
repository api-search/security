---
api_specs:
- filename: updraft-openapi.json
  format: json
  label: Updraft API
  slug: updraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/updraft/openapi/updraft-openapi.json
description: ''
domains:
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: updraft.com
  spf: true
hosts:
- cert_expires: Jan 20 18:32:31 2027 GMT
  host: updraft.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Updraft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Updraft, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Updraft
provider_slug: updraft
slug: updraft-domain-security
source_filename: updraft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: updraft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:32:31 2027 GMT\n  hsts: false\ndomains:\n- domain: updraft.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/updraft/security/updraft-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fintech
- Personal Finance
- Loans
- Open Banking
---
