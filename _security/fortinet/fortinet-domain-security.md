---
api_specs:
- filename: fortinet-openapi-generated.yml
  format: yaml
  label: FortiSIEM REST API
  slug: fortisiem-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortinet/openapi/_ae-authored/fortinet-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: fortinet.com
  spf: true
hosts:
- cert_expires: Dec 25 23:59:59 2026 GMT
  host: www.fortinet.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- host: developer.fortinet.com
  https: false
- host: api.fortinet.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fortinet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fortinet, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fortinet
provider_slug: fortinet
slug: fortinet-domain-security
source_filename: fortinet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fortinet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 23:59:59 2026 GMT\n  hsts: null\n- host: developer.fortinet.com\n  https: false\n- host: api.fortinet.com\n  https: false\ndomains:\n- domain: fortinet.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fortinet/security/fortinet-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cybersecurity
- Networking
- Firewall
- Cloud Security
- Artificial Intelligence
---
