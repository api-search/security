---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: kunyamedical.com
  spf: true
hosts:
- host: www.kunyamedical.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1127)'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 上海昆亚医疗器械股份有限公司 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 上海昆亚医疗器械股份有限公司, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 上海昆亚医疗器械股份有限公司
provider_slug: kunyamedical
slug: kunyamedical-domain-security
source_filename: kunyamedical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kunyamedical.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1127)'\n  hsts: null\ndomains:\n- domain: kunyamedical.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kunyamedical/security/kunyamedical-domain-security.yml
summary_line: DMARC
tags:
- Medical
- Equipment
- Services
- China
- Healthcare
---
