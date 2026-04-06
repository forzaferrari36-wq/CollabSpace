# ⚡ Node.js 20-alpine Base Image
FROM node:20-alpine

# Set the working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install --production

# Copy the rest of the application code
COPY . .

# Expose port 4000
EXPOSE 4000

# Start the node server
CMD ["node", "server.js"]
