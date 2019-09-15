# bullet-mongo-start.sh
This script is designed to make sure that mongod.service is running, set, and active, before it starts bulletbot.service

## Optional
This script provides you with the option of sending a report ('BulletBot Startup Status Report') to users via email about the status of bulletbot.service and mongod.service, and sends the last 20 logs of both services. This makes it easier to tell whether or not the services started and are working, instead of realizing that the bot isn't working right on discord, then having to check manually whether or not the services are active or failed to start.

To enable this feature, you will need to:

1. Make sure your system can send out messages using postfix, smtp, etc.
2. Uncomment each line below a line with 'C.1.' and the variable 'emails'
3. Add the emails you want the 'BulletBot Startup Status Report' to be  sent to, to the variable 'emails'

## Notes

* This script must be executed by root in order to get the logs from the two services. If script is set up correctly, where bullet-mango-start.service executed by root, this should not be a problem.
* Service logs are sent with the 'BulletBot Startup Status Report' (if enabled/setup) in order to provide details about what is happening with the services, so if a service could not start, it is easier to identify why it might have failed

# bullet-mongo-start.service

A service to execute bullet-mongo-start.sh on server reboot

# bulletbot.service

A service to start BulletBot after a crash or server reboot
