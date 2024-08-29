# Creating your container

you will need to create an LXC container

click on "local" (this is your storage), then "CT templates", "templates" and look for the latest version of Ubuntu LTS (long term stable).

click "Create CT" at the top right of the webui

We can add a "CT ID" but this is not necessary, the default will suffice.

We also need to create a host name, we will call ours "minecraft server".

Next we need to type in our password for proxmox. _(next)_

Now we need to select our container template, we are going to use the latest available version of Ubuntu LTS. _(next)_

We want to set a disk size, normally 50GB is more than enough and we can increase this later. _(next)_

Now we need to assign some cores, 3 is a minimum 6 is plenty, you will need to know how many cores your system has (proxmox wont stop you putting in more than you have) _(next)_

We need at least 5GiB (5000 MiB) of RAM really and the same amount of swap, but you may need more (probably up-to 16GiB), increase as you need when you are using more than 80% of the containers RAM. _(next)_

We need to set IPV4 and IPV6 to DHCP (really we should use static but when we set up port forwarding that will be done for us and DHCP is a lot easier) _(next)_

We dont need to touch DNS _(next)_

You can now check all of the settings and then press finish! (you can also close the next window)

# 







## wip




### Mod Downloads
navigate to the mods folder
`cd mods`

`wget https://cdn.modrinth.com/data/P7dR8mSH/versions/gQS3JbZO/fabric-api-0.103.0%2B1.21.1.jar

wget https://cdn.modrinth.com/data/9s6osm5g/versions/7jtvrmVP/cloth-config-15.0.130-fabric.jar

wget https://cdn.modrinth.com/data/uXXizFIs/versions/wmIZ4wP4/ferritecore-7.0.0-fabric.jar

wget https://cdn.modrinth.com/data/8oi3bsk5/versions/Mm6TmSwo/Terralith_1.21_v2.5.4.jar

wget https://cdn.modrinth.com/data/lWDHr9jE/versions/mSYrCaov/tectonic-fabric-1.21.1-2.4.1a.jar

wget https://cdn.modrinth.com/data/fALzjamp/versions/dPliWter/Chunky-1.4.16.jar

wget https://cdn.modrinth.com/data/7YjclEGc/versions/eU6PA0pr/dynamiclights-v1.8.3-mc1.17x-1.21x-mod.jar

wget https://cdn.modrinth.com/data/wGoQDPN5/versions/zoaT41Gq/vivecraft-1.21-1.1.11-b5-fabric.jar

wget https://cdn.modrinth.com/data/gvQqBUqZ/versions/5szYtenV/lithium-fabric-mc1.21.1-0.13.0.jar`
