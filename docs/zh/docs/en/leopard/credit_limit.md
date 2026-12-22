---
hide:
  - toc
---

# Credit Limit

**Credit Limit** gives the primary account fine-grained control over how sub-accounts use funds. By setting a virtual wallet limit, the primary account can effectively isolate each sub-account's budget and prevent a single sub-account from over-consuming the primary account's overall balance.

By default, sub-accounts share the primary account's real balance. Once Credit Limit is enabled, a sub-account can only view and use the **virtual wallet balance** allocated to it. When the virtual balance reaches the preset threshold, the system triggers the corresponding service protection mechanism. When a sub-account's virtual wallet balance changes from positive to negative, the system immediately sends an arrears notification SMS to the phone number bound to that sub-account.

On Compute Cloud, the amount counted for a sub-account limit includes both its cash balance and voucher balance. This combined calculation is currently supported only for Compute Cloud.

## Steps

1. In the **Credit Limit** list, you can view all sub-accounts with a limit policy and their running status.
   Click the account search box and select or search for a specific sub-account in the drop-down list to locate it quickly.
   The table shows the sub-account name, available amount, and arrears protection status.

1. Click the **Create Limit Policy** button on the right side of the page, select the target sub-account,
   set the **Available Amount** (the balance threshold that triggers service suspension; it can be set to a non-zero value),
   and configure **Stop service when in arrears**: when enabled, if the balance falls below the limit, the running resources under that sub-account will be forcibly stopped.

1. Click the **More (...)** icon at the far right of each row to perform the following operations on an existing limit policy:
   modify the **Available Amount**, toggle **Stop service when in arrears**,
   or **delete** the policy — after deletion, the sub-account reverts to sharing the primary account's real balance.

### Field Description

| Field | Description |
| --- | --- |
| Sub-account Name | The username of the sub-account with a limit policy configured. |
| Available Amount | The balance threshold a sub-account is allowed to consume. When the virtual balance reaches this value, the account is considered in arrears. For Compute Cloud, the limit calculation includes both cash and voucher balances. |
| Stop service when in arrears | A status toggle. When enabled, arrears will automatically stop the sub-account's related resources. |
