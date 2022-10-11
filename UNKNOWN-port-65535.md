Sometimes when trying to connect via SSH you may see this message:

_"Connection closed by UNKNOWN port 65535"_

Brandon Walter reported on MacAdmins Slack that sending the 

`sudo launchctl kickstart -k system/com.solarwindsmsp.bluesky`

seems to alleviate the issue.