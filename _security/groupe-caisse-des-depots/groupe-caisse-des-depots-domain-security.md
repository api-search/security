---
api_specs:
- filename: groupe-caisse-des-depots-catalog-api-openapi.yml
  format: yaml
  label: Groupe Caisse des Dépôts Catalog API
  slug: groupe-caisse-des-depots-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groupe-caisse-des-depots/openapi/groupe-caisse-des-depots-catalog-api-openapi.yml
- filename: groupe-caisse-des-depots-dataset-api-openapi.yml
  format: yaml
  label: Groupe Caisse des Dépôts Dataset API
  slug: groupe-caisse-des-depots-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groupe-caisse-des-depots/openapi/groupe-caisse-des-depots-dataset-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: caissedesdepots.fr
  spf: true
hosts:
- cert_expires: Feb 16 15:58:10 2027 GMT
  host: www.caissedesdepots.fr
  hsts: true
  hsts_max_age: 11510640000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Groupe Caisse des Dépôts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Groupe Caisse des Dépôts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Groupe Caisse des Dépôts
provider_slug: groupe-caisse-des-depots
slug: groupe-caisse-des-depots-domain-security
source_filename: groupe-caisse-des-depots-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.caissedesdepots.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:58:10 2027 GMT\n  hsts: true\n  hsts_max_age: 11510640000\ndomains:\n- domain: caissedesdepots.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/groupe-caisse-des-depots/security/groupe-caisse-des-depots-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Public Sector
- Financial Services
- Open Data
- France
- Government
---
