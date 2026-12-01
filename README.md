# Microsoft Entra Conditional Access: Block macOS Sign-ins

## Lab objective

Create a Conditional Access policy that blocks the test account TestUser01 from signing in to cloud resources from macOS, then validate the policy with Microsoft Entra sign-in logs.

## Environment and policy

- Identity: TestUser01 (lab test account)
- Policy: **Block MacOS Devices**
- User assignment: TestUser01
- Resources: all resources
- Device platform condition: macOS
- Grant control: Block access
- Client app: browser sign-in observed in the logs

## What I did

1. Created the TestUser01 test account.
2. Created **Block MacOS Devices**, assigned it to the test account, selected macOS as the device platform, and set the grant control to **Block access**.
3. Set the policy to **Report-only** and attempted a sign-in from macOS.
4. Reviewed the sign-in event. The user, resource, and macOS platform matched the policy, and the policy showed **Report-only: Failure**.
5. Changed the policy to **On** and repeated the sign-in test. The policy details showed a failure with the block grant control.
6. Reviewed the tenant''s Security Defaults configuration while troubleshooting. I disabled Security Defaults for the lab tenant and tested the policy again.

## What I learned

- **Report-only does not enforce a block.** A Report-only: Failure result means the sign-in would have failed under the policy; the report-only policy itself does not deny access.
- **Read both the Conditional Access result and the sign-in status.** A policy''s Failure result and the overall sign-in''s Success or Failure are separate fields. Check the event''s Basic info and Conditional Access details together.
- **Security Defaults and Conditional Access are alternative ways to configure identity protection.** Microsoft documents that Security Defaults must be disabled to use Conditional Access policies. This lab''s screenshots show the Security Defaults setting selected as Disabled in the side panel; the underlying page still showed the saved state as protected and the Save button was available, so that screenshot records the setting screen and not proof that the change had been saved.
- **Test the policy on a dedicated account and confirm the exact sign-in event.** Entra can create multiple events for one sign-in, across interactive and non-interactive logs and different resources.

## Evidence

All screenshots below have been redacted to remove account identifiers, tenant ID, IP addresses, and sign-in request/resource identifiers. The original screenshots were left unchanged.

### Report-only evaluation

![Sign-in log list with identifying columns redacted](172753.png)

![Report-only policy evaluation: user, resource, macOS condition, and Block grant control](172816.png)

### Sign-in log policy results

![Conditional Access policy result in the sign-in log](174658.png)

![Enabled policy evaluation with macOS matched and Block grant control](174733.png)

### Security Defaults configuration screen

![Security Defaults selection screen with tenant details redacted](173440.png)

### Policy configuration

![Block MacOS Devices policy details](175557.png)

## Notes

- This is a lab exercise, not a production deployment guide.
- Security Defaults being disabled reduces the protections they provide. For production, replace them with appropriately scoped Conditional Access policies and test with emergency access accounts in mind.
- The Security Defaults screenshot shows an unsaved selection state, so it should not be used alone to prove the setting was saved or that it caused a specific sign-in outcome.

## References

- [Microsoft Learn: Configure Security Defaults for Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Microsoft Learn: Learn about the sign-in log activity details](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details)

