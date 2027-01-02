---
api_specs:
- filename: university-of-gottingen-iiif-image-api-openapi.yml
  format: yaml
  label: University of Göttingen IIIF Image API
  slug: university-of-gottingen-iiif-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-iiif-image-api-openapi.yml
- filename: university-of-gottingen-iiif-presentation-api-openapi.yml
  format: yaml
  label: University of Göttingen IIIF Presentation API
  slug: university-of-gottingen-iiif-presentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-iiif-presentation-api-openapi.yml
- filename: university-of-gottingen-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Göttingen oai pmh API
  slug: university-of-gottingen-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-oai-pmh-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: uni-goettingen.de
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: gwdg.de
  spf: true
hosts:
- cert_expires: Dec 23 10:32:54 2026 GMT
  host: www.uni-goettingen.de
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 10 07:01:48 2027 GMT
  host: www-portal.gwdg.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 03:06:54 2027 GMT
  host: shibboleth-idp.uni-goettingen.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Göttingen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Göttingen, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Göttingen
provider_slug: university-of-gottingen
slug: university-of-gottingen-domain-security
source_filename: university-of-gottingen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uni-goettingen.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 23 10:32:54 2026 GMT\n  hsts: false\n- host: www-portal.gwdg.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 07:01:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: shibboleth-idp.uni-goettingen.de\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 23 03:06:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: uni-goettingen.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: gwdg.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-gottingen/security/university-of-gottingen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Germany
- German U15
- Public Research University
- Research Data
- Digital Library
- IIIF
- OAI-PMH
- Identity Federation
- Research Repository
---
