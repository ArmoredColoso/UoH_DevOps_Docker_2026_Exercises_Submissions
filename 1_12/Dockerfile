# Starting from ubuntu:24.04 base image
FROM ubuntu:24.04

# Expose the port in the container
EXPOSE 5001

# The working directory
WORKDIR /usr/src/app

# Install curl utility
RUN apt-get update && apt-get install -y curl

# Install the app prerequisites
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash && apt install -y nodejs

# Copy app src files to the container
COPY . .

# Install all packages
RUN npm install

# Build the static files
RUN npm run build

# Install serve package
RUN npm install -g serve

# Serve the project in port 5001
CMD ["serve", "-s", "-l", "5001", "build"]
