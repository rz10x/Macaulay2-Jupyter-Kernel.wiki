## Run thru SSH

```bash
# Server:
jupyter notebook --no-browser --port 8890

# Client:
ssh -N -f -L localhost:8890:localhost:8890 username@your_remote_host_name
open localhost:8889  # then enter token
```

## Deploy the Docker image
```bash
# Hosting Server:
docker run -p 80:8890 rzlatev/m2jk &
```