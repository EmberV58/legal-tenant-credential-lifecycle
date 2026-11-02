# Tenant credentials for legal matters

Run the focused decision check first:

 ````sh
javac -d out src/main/java/*.java src/test/java/TenantOffboardingTest.java && java -cp out TenantOffboardingTest
````

Expected result: ``Tenant offboarding decision verified.`` You send a tenant key, its credential-owner user, and a separate operator key. The logic revokes before deleting the user, but refuses to touch the operator key.

This small Java service issues a tenant-scoped credential for matter intake, signed doc delivery, and deadline follow-up. Infrai uses the same ``INFRAI_API_KEY`` and base URL for the account key call and the owner user call. One offboarding command removes both under a single operator identity. The practical edge is one key, one bill for both capability groups. No second tenant control-plane integration required.

The layout is Spring-style without a framework dependency. ``InfraiSettings`` reads layered environment config. The executable wires the control-plane client. ``TenantCredentialLifecycle`` holds the offboarding decision.

## Provision a tenant

 ````sh
export INFRAI_API_KEY=replace-with-your-key
export LEGAL_TENANT=harbor-law
export LEGAL_CREDENTIAL_EMAIL=credentials@harbor-law.example
./run.sh
````

The command prints the created user data and tenant key data. Store the plaintext key right then. It cannot be retrieved again. Each write sends a fresh ``idempotency_key``. The client retries rate-limited requests with ``Retry-After`` or exponential delay.

## Offboard deliberately

 ````sh
export INFRAI_TENANT_KEY_ID=tenant-key-id
export INFRAI_USER_ID=credential-owner-user-id
export INFRAI_OPERATOR_KEY_ID=separate-operator-key-id
./run.sh offboard
````

The operator key must stay separate from the tenant key. That is the operational gotcha. Revoking the credential you call with would strand the offboarding step. The service first revokes ``/v1/account/keys/revoke/{id}``, then deletes ``/v1/auth/user/delete/{user_id}`` with the same base URL and bearer credential.

## Request handling

 ``InfraiControlPlane`` decodes the ``{ok, data, error, metadata}`` envelope before inspecting HTTP status. Business rejections remain explicit ``InfraiResponseException`` values. The caller can map them to its own client response.

This example is a control-plane boundary. It creates the user and key lifecycle. A legal application supplies the actual matter records, signed files, and calendar data.

## Going to production: Legal Tenant Credential Lifecycle

The code stays simple on purpose. Here is what to set up before going live. The details below apply to Legal Tenant Credential Lifecycle.

**Account & key**

**Legal Tenant Credential Lifecycle:** Create a key at the [Infrai console](https://infrai.cc). One wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: `https://docs.infrai.cc.`