---
api_specs:
- filename: pubchem-compounds-api-openapi.yml
  format: yaml
  label: PubChem Compounds API
  slug: pubchem-compounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubchem/openapi/pubchem-compounds-api-openapi.yml
- filename: pubchem-structure-search-api-openapi.yml
  format: yaml
  label: PubChem Structure Search API
  slug: pubchem-structure-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubchem/openapi/pubchem-structure-search-api-openapi.yml
- filename: pubchem-utilities-api-openapi.yml
  format: yaml
  label: PubChem Utilities API
  slug: pubchem-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubchem/openapi/pubchem-utilities-api-openapi.yml
description: ''
domains:
- caa:
  - ;; connection timed out; no servers could be reached
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: nih.gov
  spf: false
hosts:
- cert_expires: Feb 18 12:58:28 2027 GMT
  host: www.nih.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 14 16:31:19 2027 GMT
  host: pubchem.ncbi.nlm.nih.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PubChem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PubChem, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: PubChem
provider_slug: pubchem
slug: pubchem-domain-security
source_filename: pubchem-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nih.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 12:58:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pubchem.ncbi.nlm.nih.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nih.gov\n  dnssec: true\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pubchem/security/pubchem-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Chemistry
- Chemical Compounds
- Drug Discovery
- Bioassay
- Life Sciences
- NCBI
- Bioinformatics
---
