# Upgrading

1. Review release notes and compatibility requirements for the target runtime, platform, and dependencies.
2. Back up source, configuration, and affected data.
3. Record current versions and keep secrets outside version control.
4. Apply updates in development or staging first.
5. Run automated checks and verify primary workflows.
6. Review logs and monitoring after deployment and retain a tested rollback plan.

For the application, verify API contracts, database migrations, authentication, authorization, environment variables, and external service integrations.

Document breaking configuration changes and operator actions before production rollout.
