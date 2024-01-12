# Objective
The goal of this is to setup my student wiki page, create a journal page and create a new image and container from the bcb420 Dockerfile.

# Progress
1. Submitted issue in the [Student Wiki repo - issues](https://github.com/bcb420-2024/Student-Wiki/issues) in order to get added to the bcb420 repository
2. Created my own [Student Wiki page](https://github.com/bcb420-2024/Isabel_Li/wiki) and started this [journal entry](https://github.com/bcb420-2024/Isabel_Li/wiki/Account-setup)
3. Updated the (main Student Wiki page)[https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki] with my Wiki page and repo
4. Downloaded and installed docker
5. Created a new image and container from the [bcb420 Dockerfile](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image)
    + Went into terminal
    + Ran `docker run -e PASSWORD=changeit -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024`.
    + Once finished, went on to web browser and entered `localhost:8787`.
    + Made a new rmarkdown file called "intro_BCB420' and made changes to the file. Then, saved it.
    + Went back into terminal and entered `Ctrl+C` to shut the docker down.
    + Entered `ls` to check if the new rmarkdown file had been saved onto my machine.
    
 # Conclusion
Today I was able to setup my repo and my student wiki page with my information and a link to my first journal entry. Then, I documented my progress in this journal entry with how I created a new image and container from the bcb420 Dockerfile.