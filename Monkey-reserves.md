## Commands
```
# Help
python3.6 scripts/import_accounts.py -h

# Import accounts. Accounts file can be in Monocle accounts.csv, Goman, Kinan or Selly format.
python3.6 scripts/import_accounts.py your-accounts-file.csv

# Or specify level
python3.6 scripts/import_accounts.py --level 30 your-accounts-file.csv

# And assign those new accounts to current instance.
python3.6 scripts/import_accounts.py --level 30 yoru-accounts-file.csv --set-instance-id
```
> your-accounts-file.csv could be in in any of the following formats-Monocle accounts csv, Goman, Kinan, Selly

## Notes

1. `ACCOUNTS_CSV` and `ACCOUNTS` configs are deprecated.

2. `accounts.pickle` and `accounts30.pickle` are deprecated. There are written only for debugging purposes.

3. A new config INSTANCE_ID is introduced. Set it to a unique value for each instance. If not set, last 32 characters of current directory string will be used by default.

4. When an account is warned or banned or sbanned, they will be hibernated and flags saved in DB and will not be used again on next restart.

5. Wrong password or unverified email will cause hibernation with `credentials` and `unverified` as reasons respectively.

## Configs introduced
```
### Swap out accounts on warning popup
#ACCOUNTS_SWAP_OUT_ON_WARN = True
#
### Set period (days) for account hibernations for each swap out category.
### Only those categories defined here will be swapped in. The rest will not attempt to swapin.
### For hibernation to work, set up cron for cleanup.py. See wiki for details.
### Default is the following.
#ACCOUNTS_HIBERNATE_CONFIG = {
#    'banned': 7.0,                     # Perma banned, we'd never know
#    'warn': 7.0,                       # Warned, mostly equal to code3
#    'sbanned': 7.0,                    # Shadow banned, will turn to warn/code3 in 3-5 days
#    'code3': 7.0,                      # Temp banned, might be good again in 2-4 weeks
#    'tempdisabled': 0.02083333333,     # 30 mins. Something was messed up and login has been temp disabled for 15 mins.
#}