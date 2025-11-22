# Use official Node.js image as base
FROM node:18-alpine

RUN apk add --no-cache \
    python3 \
    make \
    g++ \
    git \
    openssl \
    libc6-compat
# Set working directory inside container
WORKDIR /app

# Copy package.json and package-lock.json first (for caching)
COPY package*.json ./

RUN echo ">> Checking files before npm install" \
 && ls -l \
 && echo ">> Showing package.json:" \
 && cat package.json

# Install dependencies
RUN npm install 

# Copy the rest of the application code
COPY . .

# Expose the port your app runs on (default: 3000)
EXPOSE 3000

# Command to run the app
CMD ["npm", "start"]
