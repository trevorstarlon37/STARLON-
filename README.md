from http.server import HTTPServer, SimpleHTTPRequestHandler
import os

os.chdir(os.path.dirname(__file__))

class Handler(SimpleHTTPRequestHandler):
    def log_message(self, format, *args):
        print("Visite :", self.address_string())

PORT = 8000
print(f"Site lancé sur : http://localhost:{PORT}")
print("Ouvre ce lien dans ton navigateur")
HTTPServer(("0.0.0.0", PORT), Handler).serve_forever()
