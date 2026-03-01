# RabbitMQ Cluster — Ansible Playbook

Short description
- An Ansible playbook to install and configure a RabbitMQ cluster across a set of hosts.

Prerequisites
- Ansible (recommended >= 2.9)
- SSH access to all hosts listed in `inventory.ini`
- A user with `become` (sudo) privileges on target hosts
- Ensure the required ports are open: 4369, 25672, 5672, 15672

Important files
- `inventory.ini` — list of hosts and groups
- `ansible.cfg` — local Ansible configuration
- `rabbitmq-cluster.yml` — main playbook

How to run
1. Test connectivity to the inventory:

```bash
ansible all -i inventory.ini -m ping -u <user>
```

2. Run the playbook:

```bash
ansible-playbook -i inventory.ini rabbitmq-cluster.yml -u <user> --ask-become-pass
```

Usage notes
- If the playbook requires a `rabbitmq_erlang_cookie`, set the same value for all nodes (for example via `group_vars`) so nodes can join the cluster.
- Adjust variables in `group_vars` or `host_vars` for specific needs (RabbitMQ version, plugins, users, vhosts).

Brief troubleshooting
- Check SSH connectivity and sudo permissions.
- Verify firewall/NACL rules for RabbitMQ and Erlang ports.
- Inspect Ansible output/logs to find the failing task details.

Contributing
- Open an issue or submit a PR for improvements or new features.

License
- Check the repository for a `LICENSE` file; if not present, contact the repository owner for licensing clarification.

--
This README was generated automatically. If you would like a more detailed version (example `group_vars`, default variables, or HAProxy integration), let me know.
