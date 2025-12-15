# Stage 1: Build the React application
FROM node:24-alpine AS build

# Set the working directory in the container
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code by ignoring files in .dockerignore
COPY . .

# Build the React application for production
RUN npm run build

# Stage 2: Serve the built application using a lightweight web server
FROM nginx:alpine

# Copy the built files from the previous stage to Nginx html directory
COPY --from=build /app/dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start Nginx server
CMD ["nginx", "-g", "daemon off;"]