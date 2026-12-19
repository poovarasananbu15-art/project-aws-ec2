# Check Linux version
cat /etc/os-release

# Update packages
sudo dnf update -y

# Install Apache
sudo dnf install httpd -y

# Start Apache
sudo systemctl start httpd

# Enable Apache
sudo systemctl enable httpd

# Check Apache status
sudo systemctl status httpd

# Test website
curl http://localhost
