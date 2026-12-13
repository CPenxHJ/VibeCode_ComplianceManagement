# Sample data for the CTP demo

Made-up files to try the automated checks: log in as the officer, open the clause on the dashboard, click **Send to RO**, and upload the file.

| File | Clause | Log in as | What the check should find |
|---|---|---|---|
| `C1_user_access_list_dec.csv` | C1 User access review (Company Example A IT) | Gopal Raj | 1 new user (S1070), 1 removed (S1044), Bella Chua's role changed, Chen Wei disabled |
| `C1_user_access_list_no_changes.csv` | C1 User access review | Gopal Raj | No changes |
| `C5_vendor_master_dec.csv` | C5 Vendor bank details (Company Example A Finance) | Ben Lim | 1 new vendor (V-260), NetSecure's bank and account changed |
| `C8_privileged_accounts_dec.csv` | C8 Privileged account review (Company Example B IT) | Ivan Tay | 1 new account (P-05), svc-backup disabled, row count up 25% (over the 10% limit) |

C1 and C8 already have a submission waiting for approval in the demo: click **Withdraw** first, then **Send to RO**.

All names and numbers are invented.
