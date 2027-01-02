---
api_specs:
- filename: opicalc-com-openapi.yml
  format: yaml
  label: OpiCalc Clinical & Drug API
  slug: opicalc-clinical-drug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opicalc-com/openapi/opicalc-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: opicalc.com
  spf: true
hosts:
- cert_expires: Mar  3 17:35:21 2027 GMT
  host: www.opicalc.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpiCalc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpiCalc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpiCalc
provider_slug: opicalc-com
slug: opicalc-com-domain-security
source_filename: opicalc-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opicalc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:35:21 2027 GMT\n  hsts: false\ndomains:\n- domain: opicalc.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opicalc-com/security/opicalc-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Clinical Decision Support
- Drugs
- Drug Interactions
- Medical Calculators
- Clinical Guidelines
---
