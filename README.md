
EX-1 Developing a Simple Webserver

Date:17-09-2026

AIM:

To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

DESIGN STEPS:

Step 1:
HTML content creation.

Step 2:
Design of webserver workflow.

Step 3:
Implementation using Python code.

Step 4:
Import the necessary modules.

Step 5:
Define a custom request handler.

Step 6:
Start an HTTP server on a specific port.

Step 7:
Run the Python script to serve web pages.

Step 8:
Serve the HTML pages.

Step 9:
Start the server script and check for errors.

Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

PROGRAM:
from http.server import HTTPServer, SimpleHTTPRequestHandler

# Create server at localhost port 8000
server = HTTPServer(('localhost', 8000), SimpleHTTPRequestHandler)

print("Server running at http://localhost:8000")
server.serve_forever()
<html>
<body>
<h1>List of Protocols in TCP/IP Model</h1>
<ul>
<li>HTTP</li>
<li>FTP</li>
<li>SMTP</li>
<li>TCP</li>
<li>UDP</li>
<li>IP</li>
</ul>
<h3>Name: Aishlyn Blessy Joseph</h3>
<h3>Register Number: 212224040005</h3>
</body>
</html>


OUTPUT:
<img width="1392" height="911" alt="Screenshot 2026-12-27 133736" src="https://github.com/user-attachments/assets/81d1be28-adde-455d-aa6e-27b52fe02286" />


