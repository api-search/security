---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: farmersrestaurantgroup.com
  spf: true
hosts:
- cert_expires: Feb 25 14:59:48 2027 GMT
  host: www.farmersrestaurantgroup.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Farmers Restaurant Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farmers Restaurant Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Farmers Restaurant Group
provider_slug: farmers-restaurant-group
slug: farmers-restaurant-group-domain-security
source_filename: farmers-restaurant-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.farmersrestaurantgroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:59:48 2027 GMT\n  hsts: false\ndomains:\n- domain: farmersrestaurantgroup.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farmers-restaurant-group/security/farmers-restaurant-group-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Restaurant
- Management
- Point-of-Sale
- WashingtonDC
---
