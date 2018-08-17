## This document used to ubuntu
- Add group docker if it doesn't exist  
``sudo groupadd docker``
- Add $User to the docker group,notice $User should match the user's your wanted.  
Check current user:  
``whoami``  
Add user:  
``sudo gpasswd -a $User docker``
- Active the change to groups  
``newgrp docker``
- Check for that  
``docker images`` or
``docker run hello-world``