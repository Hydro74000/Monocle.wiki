Due to fork battles, webhook formatting for raids are non-standardized. A webhook adapter is provided for raids in order to adjust raid webhook depending on your needs. You can use it to set up third party programs such as PokeAlarm.

Note that you have to set NOTIFY_GYMS_WEBHOOK to True in config in order to obtain gym names from PokeAlarm.

    #####
    ## Webhook formatting config
    ##
    ## Allows configuration of outgoing raid webhooks.
    ## Defines <our field name>:<recipient's field name>
    ##
    ## The following are all the available fields for raid webhook.
    ##   "external_id", "latitude", "longitude", "level", "pokemon_id",
    ##   "team", "cp", "move_1", "move_2",
    ##   "raid_begin", "raid_battle", "raid_end",
    ##   "gym_id", "base64_gym_id", "gym_name", "gym_url"
    ##
    ## For PokeAlarm, no config is needed since it is supported out of the box.
    #
    #WEBHOOK_RAID_MAPPING = {}
    #
    ## For others, the following is an example to map rename the field `raid_seed` to `external_id`.
    #
    #WEBHOOK_RAID_MAPPING = {
    #    'raid_seed': 'external_id',
    #    'gym_name': 'name',
    #    'gym_url': 'url',
    #}

