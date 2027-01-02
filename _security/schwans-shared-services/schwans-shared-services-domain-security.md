---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: schwanscompany.com
  spf: true
hosts:
- cert_expires: Mar  6 23:59:12 2027 GMT
  host: www.schwanscompany.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Schwans Shared Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schwans Shared Services, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Schwans Shared Services
provider_slug: schwans-shared-services
slug: schwans-shared-services-domain-security
source_filename: schwans-shared-services-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.schwanscompany.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:12 2027 GMT\n  hsts: null\ndomains:\n- domain: schwanscompany.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schwans-shared-services/security/schwans-shared-services-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Food
- Manufacturing
- Services
- Supplier
---
