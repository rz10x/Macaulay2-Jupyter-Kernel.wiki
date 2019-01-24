## Connect to Jupyter running a machine you can ssh into.

Server:
```bash
jupyter notebook --no-browser --port 8889
```

Client:
```bash
ssh -N -f -L localhost:8888:localhost:8889 username@your_remote_host_name
open localhost:8889  # then enter token
```