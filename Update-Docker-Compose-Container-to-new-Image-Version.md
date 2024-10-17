After entering the folder with the `.yml` file, 
enter the following command to download the new version of the image(s)
```console
docker compose pull
```

Then run the following command to recreate the container and starting it up detached from the terminal
```console
docker compose up --force-recreate -d
```
**NOTE**: if you have made modification to the image, use also the `--build` command:
```console
docker compose up --force-recreate --build -d
```

Now, if you like to remove the old image from storage, run:
```console
docker image prune -f
```

> ATTENTION: this command will remove all unused image -> all images not used in running container!