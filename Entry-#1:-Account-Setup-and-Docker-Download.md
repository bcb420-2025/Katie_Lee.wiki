### Objectives
1. Set up account and Student Wiki page
2. Download Docker 
3. Create new image and container from BCB420 Dockerfile
***
### 1.1 Downloading Docker
* Required me to update Mac OS system: I haven't updated my Macbook ever since I bought it, so Docker did not support my current version.
* Connected Docker to GitHub account

### 1.2 Creating New Image and Container
* I ran this container in terminal, in the BCB420 directory: <br>
```
docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64
```
I made sure to add '-arm64' at the end because my laptop uses the M1 chip.
* The command resulted in the following output: <br>
<img width="576" alt="Screenshot 2025-01-12 at 11 59 08 PM" src="https://github.com/user-attachments/assets/3e9a95c5-265b-41b2-b17c-5ccaafb2903d" /> <br>
* When running `http://localhost:8787/` from Docker for this assignment, don't forget that username is rstudio and password is changeit.
* Image of localhost:8787 opened on web browser after logging in:
<img width="1430" alt="Screenshot 2025-01-13 at 12 07 23 AM" src="https://github.com/user-attachments/assets/d781db81-2623-4420-9a6b-e24471f44982" />