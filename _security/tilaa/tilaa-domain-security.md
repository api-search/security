---
api_specs:
- filename: tilaa-openapi-generated.yml
  format: yaml
  label: Tilaa REST API
  slug: tilaa-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilaa/openapi/_ae-authored/tilaa-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: tilaa.com
  spf: true
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: tilaa.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tilaa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tilaa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tilaa
provider_slug: tilaa
slug: tilaa-domain-security
source_filename: tilaa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tilaa.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: tilaa.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tilaa/security/tilaa-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Cloud Hosting
- VPS
- Infrastructure
- Serverless Containers
- Database
- GraphQL
- Netherlands
---
