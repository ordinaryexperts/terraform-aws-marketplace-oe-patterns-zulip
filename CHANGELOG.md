# Unreleased

# 3.1.0

* Update to OE Zulip Pattern version 3.1.0 - the ALB health check uses Zulip's own `/health` endpoint, Zulip is configured to trust the load balancers (real client IPs), and instances signal CloudFormation only after Zulip answers. See the pattern repo CHANGELOG for details. **Updating an existing stack replaces the instance: expect about 2 minutes of intermittent errors (502s) during the update; consider a maintenance window.**
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv310`, which the module leaves at its default); `template_url` updated to the new Marketplace-hosted version

# 3.0.0

* Upgrading to OE Zulip Pattern 3.0.0 (Zulip version 13.5, was 12.7). See the pattern CHANGELOG: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-zulip/blob/main/CHANGELOG.md
* Update `template_url` to the Marketplace-hosted 3.0.0 template
* **Upgrading an existing stack:** take a manual snapshot of the Aurora cluster first (RDS console, or `aws rds create-db-cluster-snapshot`). A failed or rolled-back update can leave the database partly migrated, and the snapshot is the only way back to 12.7
* Large organizations: Zulip 13.0 rebuilds four indexes on the message table. This takes longer, and the database needs free storage for a second copy of those indexes while it runs. The pattern builds them concurrently (`MIGRATIONS_ADD_REMOVE_INDEXES_CONCURRENTLY = True`) so the old instance keeps serving, but run the update in a maintenance window
* Security: `/etc/zulip/zulip-secrets.conf` is no longer world-readable (now `zulip:zulip` 0640) and the credential files under `/opt/oe/patterns/` are root-only; existing stacks get the fix when the update replaces the instance
* The ASG system log group now keeps logs for 90 days instead of 2 years (the app log group keeps 2 years)
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv300`, which the module leaves at its default)

# 2.2.0

* Upgrading to OE Zulip Pattern 2.2.0 (Zulip version 12.7)
* Update `template_url` to the Marketplace-hosted 2.2.0 template
* The pattern AMI is now Debian 13 (trixie) instead of Ubuntu 24.04; the SSH user for `asg_key_name` is now `admin` (was `ubuntu`)
* The pattern now waits for the Redis endpoint at boot, and the Aurora PostgreSQL engine moves from 15.13 to 15.19 (in-place upgrade on stack update; plan a maintenance window)
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv220`, which the module leaves at its default)
* Tests: use the current test-account ACM certificate

# 2.1.1

* Upgrading to OE Zulip Pattern 2.1.1 (pattern patch release, Zulip version unchanged at 12.1)
* Update `template_url` to the Marketplace-hosted 2.1.1 template
* Update `asg_instance_type` default from `t3.medium` to `t3.large` to match the 2.1.1 template's AllowedValues constraint (`t3.medium` reliably OOM-crash-loops under Zulip's worker processes and is no longer accepted)

# 2.1.0

* Upgrading to OE Zulip Pattern 2.1.0 (Zulip version 12.1)

# 2.0.0

* Upgrading to OE Zulip Pattern 2.0.0 (Zulip version 12.0)

# 1.3.0

* Upgrading to OE Zulip Pattern 1.3.0 (Zulip version 11.6)
* Update `rabbitmq_instance_class` default from `mq.t3.micro` to `mq.m7g.medium` to match the 1.3.0 template's AllowedValues constraint (`mq.m7g.*` and `mq.m5.*` are now the only supported instance classes for the RabbitMQ broker)

1.2.0
-----
* Initial Terraform module release
