# Security

[![Quality checks](https://github.com/MVladislav/ansible-security/actions/workflows/quality.yml/badge.svg)](https://github.com/MVladislav/ansible-security/actions/workflows/quality.yml)
[![Ansible Molecule Test](https://github.com/MVladislav/ansible-security/actions/workflows/ci.yml/badge.svg)](https://github.com/MVladislav/ansible-security/actions/workflows/ci.yml)

- [Security](#security)
  - [Role Variables](#role-variables)
  - [Dependencies](#dependencies)
  - [Example Playbook](#example-playbook)
  - [License](#license)

---

See the [ansible-env-setup playbooks](https://github.com/MVladislav/ansible-env-setup/tree/main/playbooks) for examples of using this role.

Molecule CI scenarios:

- Ubuntu 24.04
- Ubuntu 26.04

CI runs each listed scenario. Run these scenarios locally before applying role changes to real hosts.

## Role Variables

```yml
security_setup_services:
  auditd: true
  fail2ban: true
  usbguard: false
  snmp: false
  ssh: false

clients:
  - name: "{{ ansible_user }}"

security_fail2ban_proxmox: false

security_snmp_user: snmp
security_snmp_password: <PASSWORD>
security_snmp_encryption: <ENC>
security_snmp_location: home
security_snmp_contact: root
security_snmp_address_ipv4: "{{ omit }}"
security_snmp_address_ipv6: "{{ omit }}"
security_snmp_port_ipv4: 161
# security_snmp_port_ipv6: 161
```

## Dependencies

Developed and tested with Ansible 2.16 or newer (`systemd_service` requires ansible-core >= 2.16).

## Example Playbook

```yml
- hosts: servers
  roles:
    - role: security
      ansible_user: <TODO-USERNAME>

      security_setup_services:
        auditd: true
        fail2ban: true
        snmp: false
        ssh: true

      clients:
        - name: "{{ ansible_user }}"

      security_fail2ban_proxmox: false

      security_snmp_user: snmp
      security_snmp_password: <PASSWORD>
      security_snmp_encryption: <ENC>
      security_snmp_location: home
      security_snmp_contact: root
      security_snmp_address_ipv4: "{{ omit }}"
      security_snmp_address_ipv6: "{{ omit }}"
      security_snmp_port_ipv4: 161
      # security_snmp_port_ipv6: 161
```

## License

MIT. See [LICENCE](LICENCE).
