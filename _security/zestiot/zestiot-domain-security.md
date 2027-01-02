---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: zestiot.com
  spf: true
hosts:
- cert_expires: Feb 27 17:13:05 2027 GMT
  host: www.zestiot.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ZestIoT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZestIoT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ZestIoT
provider_slug: zestiot
slug: zestiot-domain-security
source_filename: zestiot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zestiot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:13:05 2027 GMT\n  hsts: false\ndomains:\n- domain: zestiot.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zestiot/security/zestiot-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Aviation
- Airports
- Airlines
- Ground Handling
- IoT
- Artificial Intelligence
- Turnaround Management
---
