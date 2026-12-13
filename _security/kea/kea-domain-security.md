---
api_specs:
- filename: kea-openapi-generated.yml
  format: yaml
  label: Kea DHCP API
  slug: kea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kea/openapi/_ae-authored/kea-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "trust-provider.com"
  - 0 issuewild "usertrust.com"
  - 0 iodef "mailto:hostmaster@isc.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: isc.org
  spf: true
hosts:
- cert_expires: May 11 06:23:05 2027 GMT
  host: www.isc.org
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kea DHCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kea DHCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kea DHCP
provider_slug: kea
slug: kea-domain-security
source_filename: kea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.isc.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 06:23:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: isc.org\n  dnssec: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"trust-provider.com\"\n  - 0 issuewild \"usertrust.com\"\n  - 0 iodef \"mailto:hostmaster@isc.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kea/security/kea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DHCP
- Open Source
- Server Software
- REST API
- Database Backend
- Technical Support
---
