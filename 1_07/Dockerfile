# Create an image starting from the base image: ubuntu:24.04
FROM ubuntu:24.04

# Assign our working directory
WORKDIR /usr/src/app

# Install curl utility
RUN apt-get update && apt-get install -y curl

# Copy the script.sh file into the container working directory /usr/src/app
COPY script.sh .

# Give permission to run script.sh
RUN chmod +x script.sh

# Run script.sh when execute docker run command
CMD ["./script.sh"]



