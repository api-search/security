---
api_specs:
- filename: portfolio-sharing-portfolios-api-openapi.yml
  format: yaml
  label: PortfolioSharing Portfolios API
  slug: portfolio-sharing-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portfolio-sharing/openapi/portfolio-sharing-portfolios-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: portfoliosharing.com
  spf: true
hosts:
- cert_expires: Feb 12 03:48:07 2027 GMT
  host: portfoliosharing.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PortfolioSharing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PortfolioSharing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PortfolioSharing
provider_slug: portfolio-sharing
slug: portfolio-sharing-domain-security
source_filename: portfolio-sharing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portfoliosharing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:48:07 2027 GMT\n  hsts: false\ndomains:\n- domain: portfoliosharing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/portfolio-sharing/security/portfolio-sharing-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Portfolio Tracker
- Investment App
- Financial Data
- Community Sharing
- Private Access
---
