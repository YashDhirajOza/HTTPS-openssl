# HTTPS server in C with OpenSSL

What happens before the padlock appears in your browser? This is an HTTPS server in one C file, short enough to read and find out.

## The steps

1. Load the certificate and the private key into an `SSL_CTX`.
2. Open a normal TCP socket and listen on port 443.
3. For each visitor, `SSL_accept()` does the TLS handshake.
4. Send an HTTP answer with `SSL_write()` in place of `write()`.

## Run it (Linux)

```bash
sudo apt install libssl-dev

# a certificate for testing, valid for one year
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout server.key -out server.crt -subj "/CN=localhost"

gcc server.c -o https_server -lssl -lcrypto
sudo ./https_server
```

Open <https://localhost>. The browser warns you, because you signed the certificate yourself.

It serves one visitor at a time and one fixed answer. It is for learning and not for production.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
