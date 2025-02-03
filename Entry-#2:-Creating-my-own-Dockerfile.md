## Objectives
* Create own Docker image from [bcb420-base-image](https://hub.docker.com/r/risserlin/bcb420-base-image) and add libraries
* Create a container with Docker image
* Write scripts in RNotebook with Docker image

***

## 2.1 Creating Docker Image
1. In the `Docker_Assignment` directory, create a new file named `Dockerfile` and edit with a text editor to include the following command lines:

```
# Choose the `bcb420-base-image` Docker as the base operating system
FROM risserlin/bcb420-base-image:winter2024-arm64
```
```
# Install DESeq2, enrichplot, and pheatmap libraries to the Docker image
RUN R -e 'BiocManager::install(c("DESeq2", "enrichplot"))'
RUN R -e 'install.packages("pheatmap")'
```
2. Build the new Docker image by using this command in Terminal in the `Docker_Assignment` directory, where the Dockerfile is at.
```
docker build . -t my-docker:1.0
# my-docker is the image's repository name, and 1.0 is the tag
```
<img width="794" alt="Screenshot 2025-01-13 at 2 47 36 AM" src="https://github.com/user-attachments/assets/c167198e-7f52-486c-be2c-41f953a40444" /> <br>
* The new Docker image now appears in the Docker Desktop App. 
> * For next time, to be consistent with BCB420's Docker image, name the file as `katfishy/my-docker`
> * **Kept having errors** when trying to create image without the `.` in build command, so remember to add that as it specifies that the dockerfile is in the current directory.

## 2.2 Creating Docker Container
Use the same command from [Entry 1](https://github.com/bcb420-2025/Katie_Lee/wiki/Entry-%231:-Account-Setup-and-Docker-Download#creating-new-image-and-container), and modify it so it runs the new Docker image. Run this in Terminal.
```
docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 my-docker:1.0
```
The Container is now running in `http://localhost:8787/`
## 2.3 Writing RNotebook Scripts
1. Create the random integer matrix. Set the random integers from 1-100 for simplicity, but could set the limit to even higher for more randomness.
* Added a seed for reproducibility of the matrix. <br>
<img width="519" alt="Screenshot 2025-01-13 at 3 18 37 AM" src="https://github.com/user-attachments/assets/1b21646e-8049-4af0-a598-f739573407fc" /> <br>
2. Make a dataframe mapping each gene to each fold change.
* To find fold change, find the mean control value and mean experimental value for each gene. Divide the experimental mean by the control mean. <br>
<img width="346" alt="Screenshot 2025-01-13 at 3 18 57 AM" src="https://github.com/user-attachments/assets/8db7b5ee-fc4f-4c47-b84c-228159c2991b" />
