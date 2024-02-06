# Objective
The goal of this is to create my own Docker image built from the course base [docker image](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image) and add two additional libraries to it. Then, create a basic RNotebook with model expression data and fold changes.

# Progress
1. Go into terminal and set directory to `bcb420_code` which is where we will make a `Dockerfile`
2. Create a text file with the contents shown below:
```
FROM risserlin/bcb420-base-image:winter2024
RUN R -r 'install.packages(c(“pheatmap”))'
RUN R -e 'BiocManager::install("DESeq2")'
```
3. Save the text file as 'dockerfile'
4. Run the following command `docker build -t bcb420_hw2 . -f dockerfile.txt` in the terminal. 
+ `-t` specifies the tag name and `-f` is to specify where the docker file is.
5. Run `docker run -e PASSWORD=changeit -v ${PWD}:/home/rstudio/projects -p 8787:8787 bcb420_hw2`.
6. Go to localhost:8787
7. Create a new RNotebook, `gene_exp_matrix` to create a 5 by 10 matrix of random integers with column names 'cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5' and row names 'gene1, gene2, gene3 ...'. Then, compute the fold change for each gene by dividing the average of expression values in the condition samples (cond1 - cond5) by the average of expression values in the control samples (ctrl1 - ctrl5).
8. Push the docker file `dockerfile.txt` and the basic RNotebook to my github repo.


 # Conclusion
Today I was able to make a new docker image and create a new rnotebook using the docker image. I found this homework difficult, specifically at step 4, but I was eventually able to figure it out. It was difficult because I kept on recieving an error that the Dockerfile could not be found

# References
1. https://docs.docker.com/build/building/base-images/