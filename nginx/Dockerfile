# Dockerfile
FROM nginx:alpine-slim

# Setup workdir
WORKDIR /etc/nginx

# Remove default config
RUN rm /etc/nginx/conf.d/default.conf

# Copy application nginx config
COPY nginx.conf /etc/nginx/conf.d/nginx.conf

# Docs exposed port
EXPOSE 80

# Run nginx
CMD [ "nginx", "-g", "daemon off;"]