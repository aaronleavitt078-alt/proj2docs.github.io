1. Docker setup is from the docker documentation
2. Ran “sudo dnf install docker”
3. Ok so those aren’t official and I need to delete them
4. Used this from docker docs for fedora installation: “sudo dnf remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine”
5. Ran “sudo dnf config-manager addrepo --from-repofile https://download.docker.com/linux/fedora/docker-ce.repo” to setup the docker repository
6. Ran “sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin” to install packages
7. Ran “sudo systemctl enable –now docker” to set up the daemon. 
8. I am installing seafile, a cloud hosting platform, and I assume what is also used to access hosted clouds
9. Got instructions for this part from: Seafile Community Installation - Seafile Admin Manual 
10. Created directory where the .yml file will live with “mkdir /opt/seafile”, moved into it
11. Ran: ‘wget -O "docker-compose.yml" "https://manual.seafile.com/11.0/docker/docker-compose/ce/11.0/docker-compose.yml" ’ to download the yaml file (click the link to get the file from the docs)
12. Had a 404 error running the command. I checked and I can ping the website, so I probably mistyped something.
13. I typed .yaml instead of .yml, it works now.
14. The downloaded file wasn’t  showing up, mispelled it in another place
15. Still not working, tried creating empty file first, didn’t work
16. Instead ran ‘ wget -O - "https://manual.seafile.com/11.0/docker/docker-compose/ce/11.0/docker-compose.yml" > docker-compose.yml’ to have wget send the results to stdout and redirect to the empty .yml file. Had to change the permissions of the file first
17. Modified the passwords. I may also need to do something about the file paths, but I’ll try composing it first.
18. So I don’t have docker compose. I thought the plugin got downloaded in step 6. Maybe I need to enable it or something?
19. So upon trying to install the plugin, I kept getting errors that a file from the install conflicted with a package I had installed, named docker-buildx
20. Deleting the package made the download work; it got reinstalled when I installed the docker-compose plugin. I think what happened was I had an old, unofficial version of the plugin still installed, and it made a conflict.
21. Running “docker compose version” confirms I have it installed now
22. Ran “sudo docker compose up -d”
23. It can’t get the second image specified in the .yml file
24. I tried pulling the image, and it didn’t work. I can’t pull any image
25. Restarted the daemon, was able to run hello-world
26. I was able to run the container. I don’t think I’m inside any container, but it did say that three containers were running after running the compose command: seafile, seafile -mysql, and seafile-memcached
