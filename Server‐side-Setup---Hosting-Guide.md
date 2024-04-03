## Booting up the server (using docker)

Docker is a neat utility that allows you to run instanced servers for anything you want.
This allows you to then manage your instance very easily.

If you have a linux machine, chances are you have docker pre-installed.
On windows, you will have to download it separately.

I recommend using docker via [itzg's Minecraft docker image](https://github.com/itzg/docker-minecraft-server).

## Dockerfile (docker compose)

Here is an example dockerfile that should work out of the box:
(Don't forget to update the modpack server version) 

```docker
version: "3"

services:
  mc:
    image: itzg/minecraft-server
    ports:
      - 25565:25565
      - 24454:24454/udp
    environment:
      EULA: "TRUE"
      VERSION: "1.20.1"
      TYPE: MODRINTH
      MODRINTH_LOADER: FABRIC
      OPS: "[REPLACE WITH LIST OF OPS]"
      MEMORY: "5G"
      MODRINTH_PROJECT: allexio-create+
      MODRINTH_VERSION: 1.0.0
      VANILLATWEAKS_SHARECODE: ilFuDN
    tty: true
    stdin_open: true
    restart: unless-stopped
    volumes:
      # attach a directory relative to the directory containing this compose file
      - ./data:/data

```

_Let's go through this line by line:_

- `image: itzg/minecraft-server` - The docker image I am using, I use ITZG's image, which I really recommend, you can find documentation on it [here](https://docker-minecraft-server.readthedocs.io/en/latest/).
- `25565:25565` - This is for the game's port. If you are using a custom port you will need to update this line to reflect this.
- `24454:24454/udp` - This is for the voice chat mod. You can change the port to use in the mod's config file, just don't forget to change it here as well.
- `EULA: "TRUE"` - You accept the Minecraft EULA
- `VERSION: "1.20.1"` - Your MC version, this modpack is for 1.20.1 only (for now™)
- `TYPE: MODRINTH` - I host my modpack on Modrinth
- `MODRINTH_LOADER: FABRIC` - It is a Fabric-powered modpack
- `OPS: "[REPLACE WITH LIST OF OPS]"` - You can insert a list of OPS here, or remove the line entirely and simply add OPS in game through the `/op` command
- `MEMORY: "5G"` The amount of memory you are allocating to your minecraft server, this will mostly depend on the number of players you have. This modpack was tested to run very well with 10-20 players with 5GB provided.
- `MODRINTH_PROJECT: allexio-create+` - The ID of the modpack you want to use
- `MODRINTH_VERSION: 1.0.0` - The version of the modpack you want to use - **don't forget to update this**
- `VANILLATWEAKS_SHARECODE: ilFuDN` - I add a few vanilla tweaks to my server, this is entirely optional, but I recommend using it.

## Running the server

1. Copy the above contents into a file named `compose.yml`
2. Make sure you are in the same directory as your file
3. Run the following command: `docker compose up -d` (the -d is to run it in the background)

... and you should be good to go!

## First time run of the server

When you run the server for the first time, if you want to use the soul link part of [Vanilla Refresh](https://modrinth.com/datapack/vanilla-refresh) (which I strongly recommend), you will have to:
1. Use the `/gamerule keepinventory` command from within the game (needs OP powers)
2. Run the `/function vanillarefresh:settings` command from within the game and navigate to the soul link feature and enable it.

I also strongly recommend you lower the amounts of `Mine Treasure` chests that spawn.
I personally completely remove common chests and set the probability of finding a chest to the minimum value.
This can be done by running the `/function mt:settings` command from within the game.