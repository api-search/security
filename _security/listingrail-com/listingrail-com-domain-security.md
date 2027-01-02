---
api_specs:
- filename: listingrail-com-openapi.yml
  format: yaml
  label: GrantPulse Federal Grant Alerts API
  slug: grantpulse-federal-grant-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listingrail-com/openapi/listingrail-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: listingrail.com
  spf: true
hosts:
- cert_expires: Feb 26 18:32:29 2027 GMT
  host: grants.listingrail.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ListingRail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ListingRail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ListingRail
provider_slug: listingrail-com
slug: listingrail-com-domain-security
source_filename: listingrail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grants.listingrail.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 18:32:29 2027 GMT\n  hsts: false\ndomains:\n- domain: listingrail.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/listingrail-com/security/listingrail-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Grants
- Government
- Non-Profit
- Alerts
- Usaspending
- MCP
- Federal Funding
- Business Filings
- Public Records
---
