---
api_specs:
- filename: lumen-technologies-bandwidth-api-openapi.yml
  format: yaml
  label: Lumen Technologies Bandwidth API
  slug: lumen-technologies-bandwidth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumen-technologies/openapi/lumen-technologies-bandwidth-api-openapi.yml
- filename: lumen-technologies-connections-api-openapi.yml
  format: yaml
  label: Lumen Technologies Connections API
  slug: lumen-technologies-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumen-technologies/openapi/lumen-technologies-connections-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "identrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "digicert.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: lumen.com
  spf: true
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: www.lumen.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 18 23:59:59 2027 GMT
  host: developer.lumen.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: api.lumen.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lumen Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumen Technologies, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lumen Technologies
provider_slug: lumen-technologies
slug: lumen-technologies-domain-security
source_filename: lumen-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lumen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.lumen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 23:59:59 2027 GMT\n  hsts: false\n- host: api.lumen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lumen.com\n  dnssec: false\n  caa:\n  - 0 issue \"identrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumen-technologies/security/lumen-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bandwidth
- Edge Cloud
- Fiber
- Infrastructure
- Internet
- Networks
- Networking
- Security
- Telecommunications
- Internet Service Provider
- Historical
---
