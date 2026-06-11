
# Dockerfile
FROM python:3.13-slim 

# Setup workdir
WORKDIR /app

# Copy application code
COPY app.py .

# Docs exposed port
EXPOSE 8080

# Add non-root user with UID 1001
RUN useradd -r -u 1001 appuser
USER appuser

# Run the app
CMD ["python", "app.py"]