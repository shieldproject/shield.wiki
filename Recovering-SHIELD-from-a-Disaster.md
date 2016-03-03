Disasters happen. That's why SHIELD exists. But what happens if that disaster takes down SHIELD? How can you recover everything? Here are some tips we have for ensuring an easy recovery when using SHIELD.

### Restore SHIELD first

When SHIELD is affected by a disaster, we recommend restoring SHIELD before you can restore anything else. This will enable you to use SHIELD to restore the remainder of your data in a simple and straight forward fashion. Restoring SHIELD is as simple as finding its latest database backup, manually restoring that to a new SHIELD deployment, and restarting `shield-daemon`.

To make that easier, we recommend the following:

- **Use `shield-boshrelease` for deploying** BOSH maintains the shielddb on a persistent storage disk that will survive across server failures, which improves fault tolerance for the most common failure scenarios. In the event that the persistent disk gets deleted, or the database wiped out manually, `shield-boshrelease` has a built-in emergency-recovery script, that you pass the `store_key` of the SHIELD backup to restore. To configure the emergency-recovery script, you will need to specify the `shield.agent.recovery.*` parameters in your BOSH manifest, but that can be done at any time (including when trying to restore). 
- **Separate out your shielddb backups from your other backups** Since everything is named via date + UUID, it will be difficult to find the correct archive when browsing your storage archive. If you separate out the shielddb backups with a different path in your storage archive, finding the correct archive is a matter of browsing that path to the most recently created file.
- **SHIELD automatically bzips backups** If you are not using `shield-boshrelease` and need to restore, you will need to manually unzip the archive before restoring it, either with a shield plugin, or with a manual restore. If you are using `shield-boshrelease` this is handled automatically, and  you don't need to worry about it.

### Use SHIELD to restore data to your remaining services

For each remaining service needing recovery, get it up and running again at the same IPs, using the same configuration it had before, and use `shield restore archive` to restore the data on top of it.

### Generic Disaster Recovery Plans

Your disaster recovery plan should look something like:

1. Bring shield back up (via a `bosh deploy` or `bosh cck` if using BOSH, or however you deployed it originally)
2. Find the archive you wish to restore
3. If using `shield-boshrelease`, `bosh ssh` into the shield server, and run `/var/vcap/jobs/shield-agent/bin/emergency-recovery <archive's store key - typically the path to the archive inside the remote storage>` 
   If using another mechanism, download the archive from remote storage, unzip it, manually restore it to the shield database instance, and restart the `shield-daemon` process.
4. Bring up the remaining services using the method/configuration you originally used to deploy them, and use `shield restore archive` to restore their data

### A special note for restoring BOSH

If you are going to restore the BOSH database as part of your disaster recovery, we recommend using emergency recovery mode for that as well. Don't forget to separate out your BOSH db backups from everything else (including the shielddb backups), for easier finding of the right archive. In this case, your recovery plan should be:

1. Redeploy BOSH to the same IP + configuration as before
2. Find the archive you wish to restore
3. ssh into the BOSH vm, and run `/var/vcap/jobs/shield-agent/bin/emergency-recovery <archive's store key - typically the path to the archive inside the remote storage>`
4. Exit from the BOSH vm, and run `bosh cck` on your SHIELD deployment to recover SHIELD
5. If necessary, restore shield by sshing into the SHIELD vm, and running `/var/vcap/jobs/shield-agent/bin/emergency-recovery <archive's store key - typically the path to the archive inside the remote storage>`
6. `bosh cck` the remaining services and restore them with `shield restore archive`