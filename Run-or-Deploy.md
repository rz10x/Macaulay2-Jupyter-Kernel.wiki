## Through SSH

```bash
# Server:
jupyter notebook --no-browser --port 8889

# Client:
ssh -N -f -L localhost:8889:localhost:8889 username@your_remote_host_name
open localhost:8889  # then enter token
```

## Deploy the Docker image
```bash
# Hosting Server:
docker run -p 80:8890 rzlatev/m2jk &
# write down and share token, or use a config with a password
```