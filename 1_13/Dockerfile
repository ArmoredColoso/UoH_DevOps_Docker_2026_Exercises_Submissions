# Start from golang:1.16 base image
FROM golang:1.16

# Define the working directory
WORKDIR /usr/src/app

# Copy the app file to the container
COPY . .

# Build the Project
RUN go build

# Run the default command when you use docker run command
CMD ["./server"]