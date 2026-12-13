---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: forgemedical.com
  spf: true
hosts:
- cert_expires: Feb 11 10:37:33 2027 GMT
  host: www.forgemedical.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Forgemedical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forgemedical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Forgemedical
provider_slug: forgemedical
slug: forgemedical-domain-security
source_filename: forgemedical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.forgemedical.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:37:33 2027 GMT\n  hsts: null\ndomains:\n- domain: forgemedical.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forgemedical/security/forgemedical-domain-security.yml
summary_line: TLSv1.3
tags:
- Medical
- Hemostasis
- Devices
- Surgery
- Healthcare
---
