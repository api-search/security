---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: pldspace.com
  spf: true
hosts:
- host: pldspace.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1147)'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PLD Space Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PLD Space, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PLD Space
provider_slug: pldspace-com
slug: pldspace-com-domain-security
source_filename: pldspace-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pldspace.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1147)'\n  hsts: null\ndomains:\n- domain: pldspace.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pldspace-com/security/pldspace-com-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Aerospace
- Rocketry
- Satellite
- Reusable
- Space
---
