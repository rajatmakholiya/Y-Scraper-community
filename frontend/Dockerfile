# Use the official Nginx image from Docker Hub
FROM nginx:alpine

# Remove the default Nginx configuration file
RUN rm /etc/nginx/conf.d/default.conf

# Copy our custom Nginx configuration file to the container
COPY nginx.conf /etc/nginx/conf.d/

# Copy all the frontend files to the Nginx html directory
COPY . /usr/share/nginx/html

# Expose port 80 (the default http port)
EXPOSE 80